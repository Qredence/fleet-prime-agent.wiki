# Debugging

Active contributors: Mario Zechner, kt, Zachary BENSALEM, Armin Ronacher

Where logs live and how to work through the common failure modes. For test failures specifically, see [Testing](how-to-contribute--testing); for the check chain and CI, see [Development workflow](how-to-contribute--development-workflow).

## Log channels

### `PRIME_BRIDGE_DEBUG=1` stderr traces

The only sanctioned debug channel (`AGENTS.md` keeps secrets and user content out of logs). Set it before starting the dev server (`PRIME_BRIDGE_DEBUG=1 npm run dev:web`). Trace points:

- `web/server/src/handlers/chat.ts` — `[chat] received session=…`, `[chat] session resolved; prompt len=…`, `[chat] wrote start; firing prompt`.
- `web/server/src/prime-bridge.ts` — `[bridge:<id8>] conn-event <type> <truncated JSON>` for every connection event, `[bridge:<id8>] prompt model=<provider>/<model> thinkingLevel=…`, and OpenUI prompt-state transition warnings.

### Launcher and server console output

- `scripts/prime-agent-web-launcher.mjs` logs `Web server error: …` on HTTP server errors and the bound URL (`Fleet Prime interface: http://127.0.0.1:<port>`) on startup.
- `packages/fleet-prime/bin/fleet-prime.mjs` prints `Fleet Prime production bundle is not built; starting the source web server.` when falling back to the Vite dev server, and throws `Fleet Prime is not built` when neither bundle nor source checkout is usable.

### `~/.prime/agent` state directory

The pinned runtime's agent directory (default from `prime-agent`'s `piConfig.configDir`, override with `PRIME_AGENT_CODING_AGENT_DIR`):

| Path | Content |
| --- | --- |
| `~/.prime/agent/sessions/<encoded-cwd>/*.jsonl` | Session transcripts, one JSON entry per line. Session dir resolution lives in `web/server/src/daemon-runtime.ts` (`sessionDirectoryForCwd`: env overrides `PRIME_AGENT_SESSION_DIR` / `PRIME_AGENT_CODING_AGENT_SESSION_DIR`, then per-cwd settings, then this default). |
| `~/.prime/agent/settings.json` | Per-cwd settings read by `SettingsManager` (`web/server/src/prime-config.ts`). |
| `~/.prime/agent/auth.json` | Provider credentials (`AuthStorage`). |
| `~/.prime/agent/models.json` | Model registry incl. custom providers; written by `web/server/src/custom-provider-store.ts`. |
| `~/.prime/agent/fleet-projects.json` | Fleet project registry (`web/server/src/project-registry.ts`): opaque project IDs, canonical paths, directory browse tokens. |
| `<sessions-dir>/session-artifacts/<session-id>/presentation.json` | Persisted session presentation (userBash, rlmChildren, refinements, artifactRuns, reasoning); written by `web/server/src/prime-agent-presentation.ts` next to the session file's parent directory. |
| `~/.prime/agent/logs/` | Engine diagnostics: `agent.jsonl` (shared structured log for client, daemon, providers), `client-errors.log`, `agent-traces.log`, plus a per-socket daemon log. |

The daemon socket is not under `~/.prime`: `defaultDaemonSocketPath()` is `$TMPDIR/prime-agent-<uid>/daemon.sock` (Windows: `\\.\pipe\prime-agent-daemon`), created mode 0600 in a 0700 directory with a `proper-lockfile` lease.

Repo-local: `tui-debug.log` is gitignored (`.gitignore` line 33), an upstream-era leftover where the engine TUI would log.

## Failure runbook

### Kernel not ready

Symptoms: slow first turn, IPython tool calls erroring, or `/api/chat` documented to 503 while the gate fails (`web/server/src/prime-bridge.ts` `ensureKernelReady`). The gate races `IpythonKernelProvisioner(cwd).ensure()` against a 30s timeout (`kernelTimeoutMs: 30_000` in `web/server/src/singleton.ts`), per cwd.

Diagnose:

1. `GET /api/health` returns `{ ok: true, kernel: { ok, reason }, uptimeMs }` (`web/server/src/handlers/health.ts`). `reason` is `pending`, `not-started`, or the captured error message (`IPython kernel bootstrap timeout` when the 30s race loses).
2. Requirements per `README.md`: Python 3.10 or later for the managed IPython kernel. A missing or too-old `python3` on PATH is the usual cause; the provisioner builds a kernel venv on first use.
3. `handleChatNewPost` (`web/server/src/handlers/chat-new.ts`) starts the gate in the background per project; failures surface when IPython is actually invoked rather than blocking session creation.

Fix: install/upgrade Python, delete a half-created kernel venv if present, restart the dev server so the per-cwd gate promise resets (`#kernelReadyByCwd` is in-memory on the bridge singleton).

### Daemon socket owned by a non-pinned daemon

Symptoms: session creation fails with `The Prime Agent daemon socket at <path> is owned by a non-pinned daemon (found <name>@<version>, expected prime-agent-daemon@<version>). Stop that daemon or configure a different daemon socket path.` (`web/server/src/daemon-runtime.ts`, `matchesPinnedDaemon` / `startDaemon`).

The default socket is shared by every Prime Agent installation on the machine, so a `prime-agent` installed elsewhere (or a different version) can hold it. The adapter probes the socket, accepts only the exact `DAEMON_PROTOCOL_NAME@DAEMON_PROTOCOL_VERSION` the pinned runtime declares, and refuses to attach otherwise — a newer or unrelated daemon is never mistaken for the pinned one.

Fix, in order of preference:

1. Stop the foreign daemon with its own CLI: `prime-agent shutdown --force` (stops every agent and background service; `--force` skips confirmation and kills unresponsive workers). If the foreign daemon belongs to another install, use that install's binary.
2. Alternatively point one of the daemons at a different socket (`--daemon-socket <path>` on the CLI side) so the default socket is free for the pinned runtime.
3. Then retry: `ensureFleetDaemonRunning` will spawn the pinned CLI (`<prime-agent package>/dist/bundle/cli.js --mode daemon --daemon-socket <path>`, detached) and poll the probe every 50ms for up to 30s.

Related attach-time error: `Refusing to attach to the Prime Agent daemon at <path>: expected protocol …` means the daemon started between the spawn check and the attach; restarting the turn retries the full ensure flow.

### SSE stream emits `resync-required`

Symptoms: the browser session sidebar/chat appears stale after a disconnect; the SSE stream sends a `state` frame `{ name: "agent_settled", message: "resync-required" }`.

Cause: `GET /api/chat/events` replays from the per-session ring buffer (500 frames, `ringBufferCapacity` in `web/server/src/singleton.ts`). When a client reconnects with `Last-Event-ID` pointing before the oldest buffered frame, `bridge.replaySince` returns `overflowed: true` and `web/server/src/handlers/chat-events.ts` emits the resync signal (`web/server/src/ring-buffer.ts`).

Client behavior: `web/app/src/lib/pi/use-pi-chat.ts` treats it as a cue to refetch the session transcript instead of replaying. If you see it constantly, something is producing frames faster than the 500-frame window holds; check `PRIME_BRIDGE_DEBUG=1` output for frame volume.

### HMR appears to drop bridge state

Symptoms: after editing a server file, sessions/dialogs seem to vanish or duplicate.

Rationale: TanStack Start runs API routes in-process under Vite, and Vite SSR HMR does full module restarts. Anything module-local would be destroyed, which is why the long-lived objects are pinned on `globalThis`:

- `PrimeBridge` in `web/server/src/singleton.ts` — the file's header comment documents that this keeps active `AgentSession`s, open dialog promises, and NDJSON subscriptions alive across restarts.
- `PrimeConfig` in `web/server/src/prime-config.ts` — same pattern; the getter also detects pre-upgrade singletons missing newer methods and recreates them.

If state loss happens anyway, check that new process-wide state was added the same way (a `get*()` accessor over a `globalThis` field, per [Patterns and conventions](how-to-contribute--patterns-and-conventions)) instead of as a module-level variable.

### Root pnpm accident

Symptoms: `npm run check` fails with lockfile or module-resolution errors after someone ran `pnpm install` at the repo root; stray `pnpm-workspace.yaml` (placeholder `allowBuilds`) and `pnpm-lock.yaml` at the root.

Cleanup (`AGENTS.md`): delete those two root files, re-run `npm install` at the root to restore the npm layout, and never commit them. Then `pnpm --dir web install` to confirm the web workspace is intact. Full policy in [Development workflow](how-to-contribute--development-workflow).

### Release packing failures

Symptoms: `release:pack` produces a tarball that cannot boot, or the release workflow's smoke step fails.

Tooling:

- `node scripts/check-web-release.mjs` (without `--package`) packs `packages/fleet-prime` fresh, installs it into a temporary npm prefix, boots the bundled web runtime, and verifies the HTTP surface: `/`, `/api/health`, `/api/workspace/tree`, and one client asset. Requires a prior `npm run build:web:release`. With `--package <tgz>` it tests a given artifact — that is what `.github/workflows/release-prime-agent.yml` runs against `dist-release/qredence-fleet-prime-<version>.tgz`.
- `node scripts/check-browser-smoke.mjs` esbuild-bundles a browser entry (`scripts/browser-smoke-entry.ts`) to catch engine imports leaking into browser bundles.
- The recent fix history (`fix(release): pack fleet-prime with explicit relative path`, `fix(release): detect client assets recursively in web release smoke test`) shows the two recurring failure shapes: `npm pack ./packages/fleet-prime` must use the explicit relative path, and the asset scan must walk the client bundle recursively because hashed assets nest under `dist/web/client/assets/`.

If the packed artifact misses files, inspect `files: ["bin", "dist"]` in `packages/fleet-prime/package.json` and confirm `packages/fleet-prime/dist/web/` was rebuilt.

## See also

- [Development workflow](how-to-contribute--development-workflow) — checks, CI, runtime upgrade procedure
- [Testing](how-to-contribute--testing) — deterministic doubles for reproducing adapter bugs
- [Daemon protocol](api--daemon-protocol) — protocol identity rules
- [Web API](api--web-api) — endpoint reference for `/api/health`, `/api/chat/events`
- [Patterns and conventions](how-to-contribute--patterns-and-conventions) — singleton and error-handling rules
