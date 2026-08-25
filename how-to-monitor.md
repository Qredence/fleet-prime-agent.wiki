# Monitoring

Active contributors: Mario Zechner, kt, Zachary BENSALEM

## Reality check

Fleet Prime Agent is a local, single-user application. There is **no
production observability stack**: no metrics collection, no distributed
tracing, no alerting infrastructure. If you need those, you would have to add
them. What exists is a set of local signals — a health endpoint, a structured
log file, live event streams, session transcripts, and process journals —
plus CI-level stress testing.

## Health endpoint

`GET /api/health` (handler: `web/server/src/handlers/health.ts`, route:
`web/app/src/routes/api/health.ts`) returns:

```json
{
  "ok": true,
  "kernel": { "ok": false, "reason": "not-started" },
  "uptimeMs": 123456.789
}
```

- `ok` is always `true` on any response — the endpoint itself is the
  liveness signal; if the server responds at all, the process is up.
- `kernel` reports IPython kernel readiness per resolved cwd from
  `PrimeBridge.kernelReadyState()` (`web/server/src/prime-bridge.ts`). States:
  `{"ok": false, "reason": "not-started"}` before any session touched that
  cwd, `pending` during bootstrap (the provisioner races a 30s timeout),
  `{"ok": true}` after `IpythonKernelProvisioner.ensure()` succeeded, or an
  error message as `reason` on failure. Failures also surface as 503s from
  `/api/chat/new`.
- `uptimeMs` is Node's `process.uptime()`, useful to confirm a restart
  happened.

A simple liveness probe is therefore `curl -fsS http://127.0.0.1:3000/api/health`.

## Logs

The engine routes all structured logging — coding-agent and pi-ai — into one
JSONL file:

- Path: `~/.prime/agent/logs/agent.jsonl` (override the base dir with
  `<PREFIX>_CODING_AGENT_DIR`; see `packages/coding-agent/src/config.ts`).
- Installed by `installFileLogSink` in
  `packages/coding-agent/src/core/logging.ts`: every log entry is serialized
  as one JSON line with merged context fields including `pid` and late-bound
  mode/session id (`setLogContext`). Filter by `pid` when multiple processes
  share the file.
- Size-bounded: rotation at 20 MiB keeps one generation as `agent.jsonl.old`
  (`appendRotatingLog`). Writes are best-effort and never throw into the
  caller.
- Related files in the same directory: `client-errors.log`,
  `agent-traces.log`, and per-socket daemon logs
  (`<basename>.<sha256-8>.log`).

## Live event visibility

While a session runs you can watch everything the UI sees:

- **NDJSON turn stream**: `POST /api/chat` streams `ChatStreamEvent` frames
  for the active turn.
- **SSE push channel**: `GET /api/chat/events?sessionId=` streams out-of-turn
  frames with ring-buffer replay via `LastEventId`. Replaying cursor 0 with
  curl gives you the retained history immediately.
- **Ring buffer**: each session keeps a 500-frame buffer of monotonic-seq
  events (`web/server/src/ring-buffer.ts`). Beyond 500 frames the oldest are
  evicted and replay reports overflow (`resync-required`), so it is a recent-
  history window, not an archive.
- **Session JSONL transcripts** are the durable audit trail: every message,
  tool call, tool result, and presentation revision lands in the transcript
  under `~/.prime/agent/sessions/<...>.jsonl` via `SessionManager`. Unlike
  ring buffers they survive restarts; resume reads them back verbatim.

## Process journals

Two append-only mechanisms track background processes:

- **Orphan journal**
  (`packages/coding-agent/src/core/orphan-process-journal.ts`): spawned
  process groups append `{pid, ownerPid, processStartId, active}` records to
  a journal file whose path is injected via
  `PRIME_AGENT_INTERNAL_ORPHAN_PROCESS_JOURNAL` (owned-session workers use a
  mkdtemp-style path under the system temp dir). On next start the worker reads it, re-verifies each PID against
  its recorded process-start identity (so PID reuse cannot cause a wrongful
  kill), and reaps leftovers. Read it manually to see which spawned PIDs a
  worker believed were alive.
- **Session leases** (`packages/coding-agent/src/core/session-lease.ts`):
  record which owner holds each open session, enabling stale-lease reclaim
  and the `SessionAlreadyActiveError` guard. Useful when debugging "session
  already active" after a crash.

## Telemetry (outbound, not monitoring)

The engine's telemetry module (`packages/coding-agent/src/core/telemetry.ts`)
is product analytics, not your observability tool: it batches run/session
counters and POSTs them to PrimeIntellect's endpoint when enabled. It is on
by default and can be disabled via settings or `PRIME_AGENT_TELEMETRY=false`
/ `DO_NOT_TRACK=true` / `PI_OFFLINE=true`. See [Security](security) for
the full payload description. Do not expect it to help you debug a local
instance.

## CI-level monitoring

There is no runtime alerting, but two workflows exercise the system on a
schedule/continuously (all under `.github/workflows/`):

- `ci.yml` — build + check plus a test matrix including coding-agent process
  smoke tests and kernel tests on every push/PR to main.
- `nightly-process-stress.yml` — nightly (`0 9 * * * UTC`) run of
  `test:process-stress` with `PRIME_AGENT_STRESS_WORKERS=10`, hammering
  spawn/kill/orphan-recovery paths. A red nightly is the closest thing this
  project has to a process-lifecycle alarm.

Workflow failures surface through GitHub Actions notifications; there is no
separate paging integration.

## Quick triage recipe

1. Server up? `curl http://127.0.0.1:3000/api/health` → check `uptimeMs` and
   `kernel.reason`.
2. What happened recently?
   `tail -50 ~/.prime/agent/logs/agent.jsonl | jq .` (filter `.pid`).
3. Full history of a conversation? Find the session file under
   `~/.prime/agent/sessions/` and read the JSONL directly.
4. Stray processes after a crash? Check the orphan journal path printed by
   the owning worker, then re-run the app once — recovery runs on start.

## Related pages

- [Deployment](deployment) — running instances
- [Web API](api--web-api) — full endpoint reference including `/api/health`
- [Coding-agent kernel](packages--coding-agent--kernel) — kernel lifecycle and orphan journaling detail
- [Design decisions](background--design-decisions)
