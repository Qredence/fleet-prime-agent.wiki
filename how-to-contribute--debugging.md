# Debugging

Active contributors: Mario Zechner, kt, Zachary BENSALEM

A runbook for the failures that actually occur in this repo: dev server issues, kernel provisioning, stream desync, daemon attach, and the self-inflicted pnpm-at-root corruption.

## Dev server logs and startup

- Start the web stack with `pnpm --dir web --filter @prime-agent/web dev` (or `npm run dev:web` at the root). Vite serves on port 3000; `scripts/prime-agent-web-launcher.mjs` is the production-side launcher that prints `Fleet Prime interface: http://<host>:<port>` on bind.
- `/api/health` returns `{ ok, kernel: { ok, reason }, uptimeMs }` — hit it first for any "is the backend alive" question. It never blocks on kernel boot; it is purely informational.
- Handlers are pure `Request -> Response` functions under `web/server/src/handlers/` wrapped by `wrap-api-handler`, so a 500 always carries a JSON error body worth reading before reaching for breakpoints.

## Kernel issues (venv provisioning)

The IPython kernel path:

1. `IpythonKernelProvisioner.ensure()` provisions a venv for the session's cwd. Boot-time readiness goes through `PrimeBridge.ensureKernelReady(cwd)` (`web/server/src/prime-bridge.ts`) with a 30-second timeout (`kernelTimeoutMs`).
2. State machine per cwd: `{ ok: false, reason: "not-started" }` -> `"pending"` -> `{ ok: true }` or `{ ok: false, reason: <error message> }`. Read the current state from `/api/health`; the browser polls it every 15s via `useKernelHealth` (`web/app/src/lib/pi/use-kernel-health.ts`).
3. Session creation does NOT block on the kernel: `POST /api/chat/new` fire-and-forgets the prewarm, and failures surface only when ipython is first invoked. A failing prewarm therefore shows up as tool-call errors later, not as a failed session create.

Diagnostic moves:

- Reproduce provisioning alone: `bash scripts/setup-kernel-venv.sh` runs `packages/coding-agent/src/core/kernel/bootstrap-cli.ts`.
- Fan-out behavior (boot success rate, latency percentiles, peak RSS) across three spawn modes: `node scripts/boot-bench.mjs --mode gated|ungated|forkserver --n <count>` (requires built dist).
- Kernel-heavy engine tests need the bootstrap too — see `test:kernel` in [Testing](how-to-contribute--testing).

## SSE / stream debugging

The replay machinery lives in three places worth knowing by heart:

- `web/server/src/ring-buffer.ts` — per-session ring buffer (default capacity 500). Every frame gets a monotonic integer `seq`. `replaySince(lastEventId)` returns entries with `seq > lastEventId`, and sets `overflowed: true` when `lastEventId` falls behind the oldest retained entry.
- `web/server/src/handlers/chat-events.ts` — the SSE endpoint. Reads `Last-Event-ID` header or `?lastEventId=` param, emits a `connected` frame advertising adapter capabilities, replays missed frames, sends a heartbeat comment every 15s, and on overflow emits `state.agent_settled` with message `resync-required`. First-time clients get still-pending `tool-Question` frames only (`web/server/src/sse-replay.ts` filters answered questions out of the replay).
- `web/app/src/lib/pi/use-pi-chat.ts` — client side. One `EventSource` per visible session; persists the last seq per session in `sessionStorage` under `pi:sse:last-event-id:<sessionId>` so reloads resume without a server round-trip; on `resync-required` it refetches the full transcript via `GET /api/chat/session`.

Common symptoms:

| Symptom | Cause | Fix |
| --- | --- | --- |
| Duplicated messages after reconnect | Client applied both NDJSON turn frames and SSE replay during an active turn | Expected: the reducer dedupes by identity; check you did not bypass `chat-stream-state` |
| Stale transcript after long disconnect | Ring buffer overflowed -> `resync-required` was missed | Verify the overflow frame arrives; force a fresh `GET /api/chat/session` |
| Question dialog missing after reconnect | Answered questions are filtered from replay; only pending ones replay | Confirm the dialog timed out server-side (`PendingDialogRegistry`, 60s default) vs. filtered |
| No events at all | Heartbeat absent means the connection is dead upstream of the handler | Check reverse-proxy buffering; response sets `X-Accel-Buffering: no` |

During an active turn the NDJSON stream of `POST /api/chat` is authoritative and SSE frames for that turn are skipped by design.

## Daemon attach debugging

Engine sessions are isolated worker processes supervised by a daemon (see `packages/coding-agent/docs/daemon.md`). Interactive sessions detach when the TUI closes but keep working. CLI surface:

```bash
prime-agent agents        # list running agents
prime-agent list
prime-agent attach <agent>   # reattach to a resident worker's session
prime-agent stop <agent>
prime-agent shutdown [--force]
```

Attach protocol facts that matter when debugging: clients attach with a stable identity plus a generation-aware cursor `{ generation, sequence }`; after socket loss they reattach and receive either incremental replay or a coherent snapshot (the snapshot is the recovery baseline); duplicate or retired-generation events are rejected; concurrent opens of one transcript file return `session_already_active` with the owning session ID. The web product currently attaches in-process instead (`createAgentSessionFromServices`), so daemon wire revisions do not constrain `web/server` — but CLI-level bugs reproduce through these commands.

## Profile and bench scripts

| Script | Purpose |
| --- | --- |
| `node scripts/profile-coding-agent-node.mjs --mode tui` / `--mode rpc` (aliases `npm run profile:tui` / `profile:rpc`) | Startup profiling against built dist; flags include `--runs`, `--warmup`, `--cpu-profile`, `--runtime node|bun|auto`, `--skip-build`, `--isolated-agent-dir`. Writes CPU profiles under `profiles-node/` / `profiles-bun/`. |
| `node scripts/bench-daemon-startup.mjs [--runs N]` | Daemon cold-start latency: spawns `--mode daemon`, polls the unix socket until connectable, reports ms per run plus mean. |
| `node scripts/boot-bench.mjs --mode <gated\|ungated\|forkserver> --n N` | Concurrent kernel boot benchmark; also asserts forked kernels are real (ZMQ round-trip) and namespace-isolated. |
| `node scripts/session-context-stats.mjs [--since ISO] [--cwd path] [--json]` | Scans `~/.pi/agent/sessions` JSONL transcripts; context/token statistics, bash-tool filtering (`--git-commit-or-push` shortcut). |
| `npx tsx scripts/tool-stats.ts [--sessions-dir d] [--output report.html]` | Per-tool call counts, result sizes, token estimates, error rates over recorded sessions. |

## tmux TUI recipe

Controlled-terminal testing of the interactive TUI:

```bash
tmux new-session -d -s prime-agent-test -x 80 -y 24
tmux send-keys -t prime-agent-test "cd /path/to/repo && npx tsx packages/coding-agent/src/cli.ts" Enter
sleep 3 && tmux capture-pane -t prime-agent-test -p
tmux send-keys -t prime-agent-test "your prompt" Enter
tmux send-keys -t prime-agent-test Escape        # special keys
tmux send-keys -t prime-agent-test C-o
tmux kill-session -t prime-agent-test
```

Caution: this agent often runs inside tmux itself — verify the session name before killing anything; unrelated processes may live in other sessions.

For scripted QA flows there is also the `.factory/skills/qa` family (see [Tooling](how-to-contribute--tooling)), which routes git diffs to app-specific sub-skills and writes reports to `./qa-results/report.md`.

## Browser smoke check

`npm run check:browser-smoke` bundles `scripts/browser-smoke-entry.ts` with esbuild targeting the browser platform. It catches Node-only imports leaking into browser-reachable code paths. Failure output names a temp error log containing per-location esbuild diagnostics; fix the offending import, do not weaken the entry point.

## Common errors and recoveries

### pnpm run at the repo root corrupted the npm layout

Symptoms: root `node_modules` suddenly contains a pnpm-style tree, workspace links for `@earendil-works/*` point at registry builds instead of local packages, and two stray files exist at the root: `pnpm-workspace.yaml` (placeholder `allowBuilds` values) and `pnpm-lock.yaml`.

Recovery procedure:

1. Delete the stray root `pnpm-workspace.yaml` and `pnpm-lock.yaml` (never commit them).
2. Delete the rewritten root `node_modules`.
3. Re-run `npm install` at the repo root to restore the npm workspace layout.
4. In `web/`, `pnpm install` again if its links now resolve oddly (`web/server` links `@earendil-works/*` via pnpm `link:` into the root tree).
5. Confirm with `npm run check:upstream` and a quick `git status` that nothing vendored drifted.

Prevention: npm belongs at the repo root, pnpm belongs behind `pnpm --dir web ...` inside `web/`. Never swap them.

### Other frequent ones

| Error | Cause | Action |
| --- | --- | --- |
| `Vendored engine matches upstream vX.Y.Z` fails with `drifted:` paths | Local edits (or stale build output) under `packages/` / `prime-agent-runtime/` | Revert the local change; regenerate-only files listed under `generatedPaths` (like `packages/ai/src/models.generated.ts`) are ignored by `check:upstream` |
| Pre-commit rejects the commit | Full `npm run check` ran and something failed | Fix the reported stage; see [Tooling](how-to-contribute--tooling) for what each stage means |
| `IPython kernel bootstrap timeout` | Cold venv provision exceeded the 30s gate | Check python availability, then rerun `scripts/setup-kernel-venv.sh`; inspect `reason` from `/api/health` |
| `session_already_active` | Another client owns the session lease | Attach instead of opening: `prime-agent attach <agent>`, or stop the other client |
| Web tests fail locally but pass in CI (or vice versa) | Missing system deps (Cairo/Pango/jpeg/gif/rsvg, fd, ripgrep) or un-built packages | Mirror CI: install the apt deps, run `npm run build:ci` once |

## Related pages

- [Testing](how-to-contribute--testing) — how to run each suite
- [Tooling](how-to-contribute--tooling) — check pipeline internals
- [Web server](packages--web-server) — bridge, ring buffer, event mapper details
- [Daemon](packages--coding-agent--daemon) — supervisor/worker architecture
