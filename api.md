# API

Active contributors: Zachary BENSALEM, kt, Sebastian Müller

Fleet Prime Agent exposes two independent programmatic surfaces. They do not
talk to each other: the web stack is in-process, the daemon is
socket-based.

| Surface | Where it lives | Transport | Consumers |
| ------- | -------------- | --------- | --------- |
| Fleet Web HTTP API | `web/app/src/routes/api/` (thin TanStack Start routes) delegating to `web/server/src/handlers/` | HTTP: NDJSON turn stream over POST, SSE push channel, JSON REST | The Qredence browser UI (`web/app`, `web/design`). No auth; binds to `127.0.0.1`. |
| Daemon RPC protocol | `packages/coding-agent/src/modes/daemon/daemon-protocol.ts` plus ~25 sibling modules (vendored upstream) | JSONL frames over a local Unix socket (Windows named pipe) | TUI and other engine clients through `DaemonAgentConnection` / the `AgentConnection` seam. Not used by `web/server` today. |

Why two surfaces exist:

- The Fleet web product drives agent sessions inside its own Node process
  (`PrimeBridge` in `web/server/src/prime-bridge.ts`), so its HTTP handlers
  call engine APIs directly. See [packages/web-server.md](packages--web-server).
- The daemon exists so TUI sessions outlive their terminal client. Its
  protocol is owned by upstream `PrimeIntellect-ai/prime-agent`; Fleet only
  consumes it through syncs. See
  [packages/coding-agent/daemon.md](packages--coding-agent--daemon).

Both stream agent activity as events — NDJSON `ChatStreamEvent` lines on the
web side, sequenced `session_event` envelopes on the daemon side — but the
shapes, versioning schemes (`FLEET_ADAPTER_CAPABILITIES` vs.
`DAEMON_PROTOCOL_VERSION`/`DAEMON_SCHEMA_REVISION`), and consumers are fully
separate. End-to-end streaming behavior:
[features/streaming-chat.md](features--streaming-chat). System context:
[overview/architecture.md](overview--architecture).

## Pages

| Page | Covers |
| ---- | ------ |
| [web-api.md](api--web-api) | Every HTTP endpoint verified against route files: method, path, purpose, request/response shapes, error behavior; NDJSON and SSE framing; `Last-Event-ID` replay semantics; the error envelope from `web/server/src/wrap-api-handler.ts`. |
| [daemon-protocol.md](api--daemon-protocol) | Socket discovery, `daemon_hello` handshake and version negotiation, command/event envelope, key RPC methods with cursor-based replay, the supervisor-to-worker protocol split, and the rule that protocol changes arrive only via upstream sync. |

## Cross-cutting rules

- Browser code never imports `@earendil-works/*`; it speaks HTTP only.
  Engine imports are confined to `web/server`.
- Vendored code under `packages/` and `prime-agent-runtime/` is never edited
  locally; changes to either surface's engine side come from
  `node scripts/sync-upstream.mjs --apply <tag>`.
- When an upstream sync raises daemon protocol constants or touches the
  adapter-consumed exports, update `web/server` in the same PR per
  `AGENTS.md` and review `web/docs/architecture/fleet-adapter-contract-v1.md`.
