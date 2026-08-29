# How to monitor

Active contributors: kt, Zachary BENSALEM, Sebastian Müller, Seth Karten

Fleet Prime has **no metrics, tracing, or alerting infrastructure**. There is
no Prometheus endpoint, no OpenTelemetry exporter, and no log aggregation.
Observability is a handful of local signals you check by hand. This page is
the complete list.

## Health endpoint

`GET /api/health` (`web/server/src/handlers/health.ts`) is the only
machine-checkable signal:

```json
{ "ok": true, "kernel": { "ok": true }, "uptimeMs": 123456 }
```

- `ok` — process liveness; always true if the server answered.
- `kernel` — IPython kernel readiness for the request's working directory,
  from `PrimeBridge.kernelReadyState(cwd)`.
- `uptimeMs` — `process.uptime()`, useful for spotting unexpected restarts.

The release smoke test (`scripts/check-web-release.mjs`) and the source
installer smoke test both probe this endpoint, so it is the canonical "is it
up" check.

### Kernel readiness gate

`PrimeBridge` provisions one IPython kernel per working directory
(`IpythonKernelProvisioner.ensure`, 30s timeout) and tracks per-cwd state in
`#kernelStateByCwd`. `kernelReadyState` reports:

| State | Meaning |
| --- | --- |
| `{ ok: false, reason: "not-started" }` | No provisioning attempted yet for this cwd |
| `{ ok: false, reason: "pending" }` | Provisioning in flight |
| `{ ok: true }` | Kernel ready |
| `{ ok: false, reason: "<error>" }` | Provisioning failed; reason carries the failure (for example `"no kernel"`) |

A chat turn waits on the readiness gate, so a `failed` kernel state shows up
as a stalled or failed turn in the UI before it shows up anywhere else.

## Debug traces

Setting `PRIME_BRIDGE_DEBUG=1` in the server environment turns on stderr
trace logging in `web/server/src/handlers/chat.ts` (request lifecycle) and
`web/server/src/prime-bridge.ts` (event dispatch and kernel gate). It is off
by default and writes only to stderr, so it appears in the launcher's
console output. There is no log level system beyond this flag.

## Daemon socket health

`web/server/src/daemon-runtime.ts` keeps the upstream daemon honest with
`probeDaemon(socketPath)`: connect with a timeout, wait for the hello frame,
and require `DAEMON_PROTOCOL_NAME@DAEMON_PROTOCOL_VERSION` to match the
pinned runtime exactly. The probe returns `compatible`, `incompatible`
(with the found vs expected versions in `detail`), or `unreachable` — an
incompatible or unreachable daemon is replaced by spawning the pinned CLI
with `--mode daemon`. Daemon and client logs land in
`~/.prime/agent/logs/` (one JSON-lines log per daemon socket). See
[Daemon protocol](api--daemon-protocol).

## SSE liveness

`GET /api/chat/events` (`web/server/src/handlers/chat-events.ts`) emits an
SSE comment line `: heartbeat` every 15 seconds. These keep proxies and
browsers from declaring the connection dead and are the only built-in
connection-liveness signal. Missed frames are replayed from the per-session
ring buffer (500 frames) via `Last-Event-ID`; overflow produces a
`state: resync-required` frame telling the client to rehydrate the session.

## Where logs and artifacts land

| Signal | Location |
| --- | --- |
| Launcher/server console | stdout/stderr of the `fleet-agent` process (where `PRIME_BRIDGE_DEBUG=1` traces appear) |
| Session transcripts | `~/.prime/agent/sessions/<sessionId>.jsonl` — the full authoritative record of every turn |
| Session presentation sidecar | `~/.prime/agent/session-artifacts/<sessionId>/presentation.json` |
| Daemon and client logs | `~/.prime/agent/logs/` |
| Daemon socket | `$TMPDIR/prime-agent-<uid>/daemon.sock` |

The `scripts/` directory also has ad-hoc analysis tools (`stats.ts`,
`cost.ts`, `session-context-stats.mjs`) that parse the JSONL transcripts for
usage and cost reporting; run them with `npx tsx` when you need numbers.

## Telemetry

The web adapter passes `telemetryDisabled: true` into the runtime session
config (`web/server/src/daemon-runtime.ts`, and the in-process test
connection in `web/server/src/in-process-test-connection.ts`), so the
adapter itself never emits telemetry. There is nothing to monitor on the
telemetry side because there is none.

## Practical checks

1. `curl -s http://127.0.0.1:3000/api/health` — liveness plus kernel state.
2. Watch the launcher console; set `PRIME_BRIDGE_DEBUG=1` when a turn
   misbehaves.
3. Inspect `~/.prime/agent/sessions/<id>.jsonl` for the ground truth of what
   the model did.
4. Check `~/.prime/agent/logs/` when the daemon will not start or keeps
   being respawned.

## Related

- [Deployment](deployment) — full state-location table
- [Daemon protocol](api--daemon-protocol) — hello handshake and versioning
- [Web API](api--web-api) — `/api/health` and `/api/chat/events`
- [Debugging](how-to-contribute--debugging) — developer-side debugging flow
