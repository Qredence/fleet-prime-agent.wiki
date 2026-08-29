# Daemon protocol

Active contributors: Zachary BENSALEM

The Prime Agent engine runs as a daemon process with per-session workers,
spoken to over a unix socket. Fleet never embeds the engine in-process in
production; `web/server/src/daemon-runtime.ts` is the single integration
point. Everything on this page describes the engine-side protocol that the
pinned runtime (`PRIME_AGENT_RUNTIME.json`, currently `prime-agent` 0.8.1)
exposes, and the compatibility rules Fleet wraps around it. The HTTP surface
that sits above this is the [Web API](api--web-api).

## Socket and identity

- `defaultDaemonSocketPath()` (exported by `prime-agent`) resolves to
  `daemon.sock` inside `$TMPDIR/prime-agent-<uid>/` on Unix (named pipe
  `\\.\pipe\prime-agent-daemon` on Windows). The engine enforces socket mode
  `0600` and directory mode `0700`, with a `proper-lockfile` lease so only
  one daemon owns the path.
- Fleet shares that default socket with the CLI: if a daemon is already
  listening there, Fleet reuses it; otherwise it spawns one.
- On connect, the daemon sends a hello envelope carrying
  `protocol: { name, version }`. The pinned runtime exports
  `DAEMON_PROTOCOL_NAME = "prime-agent.daemon"` and
  `DAEMON_PROTOCOL_VERSION = 7`.
- `matchesPinnedDaemon(hello)` accepts only that exact identity. A daemon
  reporting any other name or version is treated as foreign: probes report
  `incompatible` with a `found X@Y, expected prime-agent.daemon@7` detail,
  `startDaemon` refuses to spawn alongside it, and `connectFleetDaemon`
  refuses to attach. This prevents a newer or unrelated daemon from being
  mistaken for the pinned one.

## Lifecycle

`ensureFleetDaemonRunning(cwd, socketPath)` (deduplicated per socket path):

1. Probe: `new DaemonClient(socketPath)` → `client.connect(1000)` →
   `client.waitForHello(1000)`. Compatible → done. Incompatible → throw.
   Unreachable → continue.
2. Spawn the pinned CLI detached:
   `node <runtime>/bundle/cli.js --mode daemon --daemon-socket <path>` with
   `stdio: "ignore"` and `child.unref()`.
3. Poll-probe every 50 ms until compatible, with a 30 s startup deadline
   (`DAEMON_STARTUP_TIMEOUT_MS`). A foreign daemon claiming the socket during
   startup aborts the wait immediately.

## Session create and attach

`openDaemonConnection` creates a **resident** session through the daemon RPC:

```ts
const response = await client.request({
  type: "create",
  ...(sessionPath ? { sessionPath } : {}),
  config: runtimeConfig(cwd, thinkingLevel, openUIPrompt),
  lifecycle: "resident",
});
```

- `runtimeConfig(cwd, thinkingLevel, openUIPrompt)` builds the
  `AgentSessionRuntimeConfig`: `cwd`, `agentDir`, `sessionDir`
  (resolved by `sessionDirectoryForCwd` from
  `PRIME_AGENT_SESSION_DIR`/`PRIME_AGENT_CODING_AGENT_SESSION_DIR`, then the
  settings `sessionDir`, then `<agentDir>/sessions`), `telemetryDisabled:
  true`, optional `thinking`, and `appendSystemPrompt: [openUIPrompt.prompt]`
  when OpenUI prompting is enabled.
- The response `data` must be a `SessionSummary` (validated by
  `isSessionSummary`: `id`, `sessionId`, `cwd` all strings). The active
  session is `data.activeSessionId ?? data.id`, and `data.sessionFile`
  records the persisted JSONL transcript path used for later resume.
- Attach options passed to `DaemonAgentConnection.attach`:

```ts
DaemonAgentConnection.attach(client, activeSessionId, {
  closeClientOnDispose: true,
  recoverDaemon: () => ensureFleetDaemonRunning(options.cwd, socketPath),
  sendClientEnv: false,
  supportsExtensionUi: true,
});
```

`recoverDaemon` lets the connection re-ensure the daemon if it disappears
mid-session; `sendClientEnv: false` keeps the server environment out of the
worker; `supportsExtensionUi: true` enables extension UI context events.

The daemon fixes `appendSystemPrompt` at worker creation, but Fleet toggles
the OpenUI prompt per request. `createReconfigurableConnection` wraps the
connection in a proxy that reopens the same persisted session between turns:
wait for idle, dispose, `kill` the old worker, `create` again with the same
`sessionPath` and the new prompt, then resubscribe all event listeners. This
is why a Fleet session maps to a sequence of daemon workers over one
persisted transcript.

## Other daemon requests Fleet uses

| Request | Shape | Used for |
| --- | --- | --- |
| `create` | `{ type, sessionPath?, config, lifecycle: "resident" }` | New session and OpenUI reconfiguration |
| `kill` | `{ type, activeSessionId }` | Terminate a worker (before reconfigure, before deletion) |
| `delete_saved_session` | `{ type, sessionPath }` | Remove a persisted session file without an active session context |
| `list` | `{ type, all: true, sessionDir, cwd? }` | Session catalog: `data.sessions` is an array of `SessionSummary` rows |

`SessionSummary` (engine type) carries the row data behind session listings:
`id`/`sessionId`/`activeSessionId`, `sessionFile`, `cwd`, `lifecycle`
(`draft`/`live`/`archived`), `activity` (`working`/`idle`), `isStreaming`,
`isSessionActive`, `attachedClients`, `messageCount`, model and thinking
level, plus RLM/parent fields. Fleet normalizes these rows in
`web/server/src/session-list.ts` and derives the HTTP-level `status`
(`running`/`idle`/`interrupted`/`failed`) in `handlers/projects.ts`.

## Session deletion order

`PrimeBridge.deleteSession` (`web/server/src/prime-bridge.ts`) deletes in a
fixed order so a worker never references a deleted transcript:

1. Flush/cancel pending presentation writes and dialogs.
2. Unsubscribe from connection events and `abort()` the run.
3. `terminate()` → daemon `kill` of the worker.
4. `deleteSessionFile?.(sessionPath)` → daemon `delete_saved_session`
   (falls back to `connection.deleteSavedSession` for non-daemon
   connections).
5. `dispose()` the connection, drop the session from the registry, ring
   buffer, and caches.
6. Delete managed attachments and plan-presentation sidecars, clear the
   session's project assignment.

## Adapter contract v1

Fleet layers its own versioning on top of the engine protocol, specified in
`web/docs/architecture/fleet-adapter-contract-v1.md`:

- **Capability identity.** `FLEET_ADAPTER_CAPABILITIES` in
  `web/protocol/src/chat-protocol.ts` is
  `{ protocolVersion: 1, schemaRevision: 1, features:
  ["reasoning-summary-v1"] }`. The shape is forward-tolerant: consumers only
  gate on feature strings they know.
- **Negotiation.** Capabilities are advertised in the first `start` frame of
  `POST /api/chat` and re-advertised in the SSE `connected` frame (the
  `start` frame is never ring-buffered, so reconnects need the SSE copy).
  Missing or malformed capability data disables only the corresponding
  enhancement.
- **Runtime baseline.** Fleet tracks the stock `PrimeIntellect-ai/prime-agent`
  tarball pinned in `PRIME_AGENT_RUNTIME.json` (currently 0.8.1; the daemon
  protocol revision of that tarball is 7). The pin, its SHA-256, and the
  web-server dependency must always match; `scripts/check-prime-agent-runtime.mjs`
  enforces this.
- **Event mapping ledger.** The contract records the upstream-to-Fleet frame
  mapping: `agent_start`/`turn_*` → `state`, assistant `text_delta` →
  `delta`, tool start/update/end → `tool`, `session_action_update` →
  `queue`, compaction/retry → `compaction`/`retry`, plan state → `plan`,
  `auth_stale` → terminal `error`, extension dialogs → `tool-Question`,
  `agent_end` → `state.agent_settled` + `done`. Upstream `thinking_delta`
  is suppressed under `reasoning-summary-v1`: raw detailed reasoning never
  reaches live frames, transcripts, copy, or export; only controlled
  `reasoning` presentations with a fixed step vocabulary are emitted.
  Unknown runtime events are ignored by the mapper behind a compile-time
  exhaustiveness tripwire until Fleet supplies a browser-safe presentation.
- **Upstream ownership.** The daemon protocol, engine behavior, and
  credentials are upstream-owned. Fleet maps them only at the server
  boundary and never patches the runtime package (AGENTS.md: "Do not add or
  restore vendored Prime Agent source trees", "Daemon Protocol Changes").
  When a pinned runtime upgrade changes the protocol or schema revision:
  review `web/docs/architecture/fleet-adapter-contract-v1.md`, update
  `web/server`, and run the daemon-runtime and bridge parity tests in the
  same PR.

## Parity tests

Adapter compatibility is regression-tested against deterministic doubles,
never real provider APIs:

| Test file | Covers |
| --- | --- |
| `web/server/src/__tests__/daemon-runtime.test.ts` | Socket probing, pinned-identity rejection, spawn/wait, session create request shape, attach options, kill/delete_saved_session/list flows |
| `web/server/src/__tests__/prime-bridge.test.ts` | Bridge session lifecycle, resume/fork/delete ordering, presentation handling |
| `web/server/src/__tests__/event-mapper.test.ts` | The event mapping ledger: frame conversion, tool categorization, reasoning suppression |
| `web/server/src/__tests__/fleet-contract.test.ts` | Protocol schema boundaries (ids, attachment limits, tool parts) |

## Key source files

| File | Role |
| --- | --- |
| `web/server/src/daemon-runtime.ts` | Socket probe/spawn, identity check, session create, attach, reconfiguration proxy, list/kill/delete requests |
| `web/server/src/prime-bridge.ts` | Session registry consuming `WebAgentConnection`; deletion ordering |
| `web/server/src/session-list.ts` | `SessionSummary` normalization for HTTP rows |
| `web/protocol/src/chat-protocol.ts` | `FLEET_ADAPTER_CAPABILITIES`, `ChatStreamEvent`, presentation types |
| `web/docs/architecture/fleet-adapter-contract-v1.md` | Contract v1: versioning, mapping ledger, privacy policy |
| `PRIME_AGENT_RUNTIME.json` | Pinned runtime tarball and SHA-256 |
