# Daemon RPC protocol

Active contributors: kt, Sebastian Müller, Seth Karten

The daemon RPC protocol is the engine-owned JSONL transport between Prime
Agent clients (TUI, agents view, headless/ACP runners) and the background
daemon that keeps agent sessions alive. It is vendored verbatim under
`packages/coding-agent/src/modes/daemon/` — Fleet does not develop it. The
Fleet web stack does not use this protocol today: `web/server` drives
sessions in-process through `PrimeBridge` instead
([packages/web-server.md](packages--web-server)).

Architecture context: [packages/coding-agent/daemon.md](packages--coding-agent--daemon).
Wire-shape reference for the web surface: [web-api.md](api--web-api).

## Versioning rules

Defined in `packages/coding-agent/src/modes/daemon/daemon-protocol.ts`
(current values as of the pinned upstream tag):

| Constant | Value | Meaning |
| -------- | ----- | ------- |
| `DAEMON_PROTOCOL_NAME` | `"prime-agent.daemon"` | Protocol identifier echoed in every envelope and hello. |
| `DAEMON_PROTOCOL_VERSION` | `7` | Coarse wire version; also `DAEMON_COMMAND_ENVELOPE_MIN_PROTOCOL_VERSION`, so every envelope must carry protocol 7 or newer. |
| `DAEMON_SCHEMA_REVISION` | `22` | Monotonic field-level revision (revision history is documented in comment lines above the constant, e.g. revision 22 scopes ACP MCP replacement to a connection owner). |
| `DAEMON_SCHEMA_ID` | `"protocol-7-schema-22-4d515169dc6b"` | Exact schema fingerprint used for stale-daemon detection. |

Per-command/per-event compatibility lives in `DAEMON_COMMAND_COMPATIBILITY`
and `DAEMON_OUTBOUND_COMPATIBILITY`: each entry records `minProtocol`,
optional `minSchemaRevision`, and optional required server `capability`.
Clients must check these before sending; the client in
`packages/coding-agent/src/modes/daemon/daemon-client.ts` rejects commands
whose requirements are unmet by the connected daemon's hello.

Protocol changes arrive only through upstream syncs:
`node scripts/sync-upstream.mjs --apply <tag>`. When a sync raises
`DAEMON_PROTOCOL_VERSION` or `DAEMON_SCHEMA_REVISION`, review
`web/docs/architecture/fleet-adapter-contract-v1.md` and update `web/server`
in the same PR per `AGENTS.md`. Never edit anything under `packages/`.

## Socket discovery

Implemented in `packages/coding-agent/src/modes/daemon/daemon-socket.ts`:

- Default path: `<tmpdir>/prime-agent-<uid>/daemon.sock` on Unix;
  `\\.\pipe\prime-agent-daemon` on Windows.
- Override: the CLI flag `--daemon-socket <path>` (`main.ts` normalizes it,
  resolving relative paths after `--cwd`). The same value flows into
  self-update restarts via `--mode daemon --daemon-socket <path>` worker
  launches.
- The socket directory is created with mode `0700`; sockets get mode `0600`;
  startup takes a `proper-lockfile` lease on the socket path so concurrent
  supervisors cannot race; stale sockets are probed with a connect attempt
  before cleanup.

Log location for a given socket: `getDaemonLogPath(socketPath)` in
`packages/coding-agent/src/config.ts` writes to
`<agentDir>/logs/<basename>.<sha256-prefix>.log`, keeping distinct sockets
with the same basename separate.

## Handshake and version negotiation

1. Client connects (`DaemonClient.connect`) and waits up to 3 s for the
   unsolicited `daemon_hello` frame — the first line the daemon sends on
   every connection:

   ```json
   {
     "type": "daemon_hello",
     "socketPath": "/tmp/prime-agent-501/daemon.sock",
     "protocol": { "name": "prime-agent.daemon", "version": 7 },
     "schemaId": "protocol-7-schema-22-4d515169dc6b",
     "appVersion": "<VERSION>",
     "runtime": { "buildId": "...", "executablePath": "..." },
     "supervisorGeneration": "...",
     "supervisorPid": 1234,
     "clientId": "daemon-client:<uuid>",
     "serverCapabilities": ["attach_snapshot", "event_sequence", "..."]
   }
   ```

2. Staleness check (`probeDaemonVersion` in
   `packages/coding-agent/src/cli/daemon-launch.ts`): a running daemon is
   current only when `hello.protocol.version === DAEMON_PROTOCOL_VERSION`,
   `hello.schemaId === DAEMON_SCHEMA_ID`, and
   `hello.appVersion === VERSION`. Otherwise the client reports it as stale
   and replaces it.
3. Per-command gating: before sending, the client evaluates
   `getDaemonCommandCompatibilities(command)` against the hello's
   `protocol.version` / `schemaRevision` / advertised capabilities and throws
   `DaemonCapabilityUnavailableError` when unmet. Envelopes are stamped with
   `min(hello.protocol.version, DAEMON_PROTOCOL_VERSION)`, never below
   `DAEMON_COMMAND_ENVELOPE_MIN_PROTOCOL_VERSION`.

## Message envelope

One JSON object per line in both directions. Bare command objects are
accepted, but clients send envelopes built by `createDaemonCommandEnvelope`:

```json
{
  "type": "command",
  "id": "<DaemonCommandId>",
  "protocol": { "name": "prime-agent.daemon", "version": 7 },
  "clientId": "daemon-client:<uuid>",
  "command": { "type": "list" }
}
```

Responses (`success(id, ...)` / `failure(id, ...)`) correlate by `id`:

```json
{ "id": "...", "type": "response", "command": "list", "success": true, "data": {} }
{ "id": "...", "type": "response", "command": "prompt", "success": false, "error": "...", "errorInfo": { "code": "session_already_active", "sessionPath": "..." } }
```

Structured `errorInfo` codes: `missing_session_cwd`,
`session_import_file_not_found`, `session_already_active`,
`command_result_uncertain` (used after reconnect replays).

Server-pushed events are wrapped by `createDaemonEventEnvelope` with
monotonic sequencing metadata:

```json
{
  "type": "event",
  "id": "<activeSessionId>:42",
  "protocol": { "name": "prime-agent.daemon", "version": 7 },
  "activeSessionId": "...",
  "sequence": 42,
  "cursor": { "generation": "<activeSessionId>", "sequence": 42 },
  "emittedAt": "2026-01-01T00:00:00.000Z",
  "event": { "type": "session_event", "activeSessionId": "...", "event": {} }
}
```

Outbound types (`DaemonOutbound`): `response`, `session_list_progress`,
`session_list_item`, `daemon_hello`, `daemon_closing`,
`heartbeats_changed`, `session_event`, `side_question_event`,
`session_status`, `session_replaced`, `session_resynced`,
`session_attached`, `session_snapshot_begin/chunk/end/failed`,
`session_detached`, `session_closed`, `extension_ui_request`,
`extension_error`.

Unparseable lines are answered with an error response whose id is recovered
by `salvageDaemonCommandId`, so senders fail fast rather than timing out.

## Key request methods

`DaemonCommand` is a large discriminated union (~100 variants); the table
covers the ones clients exercise most. All take `activeSessionId` where a
session is involved.

### Session catalog and attach

| Command | Purpose | Response data |
| ------- | ------- | ------------- |
| `list` | Active sessions (`all?`, `cwd?`, `includeClientOwned?`). | `{sessions: SessionSummary[], busyClientOwnedSessionCount?}` |
| `list_saved_sessions` | On-disk session catalog with streaming progress events (`session_list_progress`, `session_list_item`). | saved-session infos |
| `create` | Start a session worker (`sessionPath?`, `name?`, `config?`, `lifecycle: resident\|client_owned`, allowlisted client `env`). | active session id |
| `attach` | Attach with snapshot + replay. Carries `capabilities`, optional `resumeCursor`, `telemetryDisabled`, `recoveryConfig` (client-owned recovery). | `DaemonAttachResult`: `snapshot` (summary, state, messages, tree, children), `replay`, `lastEventSequence/Cursor`, `snapshotStream?` for chunked transfer |
| `reattach` | Switch an attached client to another session. | same shape as `attach` |
| `detach` / `kill` | Detach this client / terminate a session. | ack |
| `complete_owned_session` / `promote_owned_session` | Finish or hand off a client-owned session (capability `client_owned_sessions`). | ack |

Attach-time event-cursor replay: clients remember the last observed
`{generation, sequence}` cursor. On re-attach they pass it as
`resumeCursor`; `createDaemonReplayInfo` classifies the result as
`complete` (nothing missed), or `unavailable` with a reason —
`event_generation_changed`, `resume_cursor_ahead_of_session`, or
`event_replay_not_available` — telling the client to resync from the
snapshot instead of trusting replay.

### Prompting and turn control

| Command | Purpose |
| ------- | ------- |
| `prompt` | Submit a user turn (`message`, `content?`/`images?`, `streamingBehavior: steer\|followUp`, `queueIfBusy`, optional `admissionId` for cancellable admission). Turn output arrives asynchronously as `session_event`s (`AgentEvent`s plus adapter events like `ipython_sent_agent_message`). |
| `prompt_and_wait` | Same but resolves only when the turn settles. |
| `steer` / `follow_up` | Enqueue mid-turn guidance or follow-ups. |
| `cancel_prompt_admission` | Cancel a queued prompt before delivery; `cancelOwned: true` also targets session-owned not-yet-started work (revision 20). |
| `abort` | Abort the running turn. |
| `wait_for_idle` / `wait_for_headless_completion` | Block until idle / headless run completes (optionally with the RLM quiescence barrier). |

Events stream back as `session_event` frames carrying `AgentConnectionSessionEvent`s
(`AgentEvent` plus engine extras), sequenced with the envelope metadata
above.

### Session management

| Command | Purpose |
| ------- | ------- |
| `new_session` | Start a fresh session from the current one (`parentSession?` lineage only — there is no `seedMessages` field at protocol 7/schema 22; initial content goes through `prompt`/`restore_next_turn`). |
| `switch_session` | Load a session file into the live slot. |
| `fork` | Branch from a message entry (`entryId`, `position: before\|at`). |
| `navigate_tree` | Move within the session tree. |
| `compact` | Compact context with optional `customInstructions`; returns a compaction result. `abort_compaction` cancels. |
| `rename` / `set_session_name` | Rename active or saved sessions. |
| `import_jsonl` / `export_html` / `export_jsonl` | Session file I/O. |
| `get_messages` / `get_state` / `get_session_tree` / `get_session_context` / `get_system_prompt` | Read-side accessors. |
| `set_model` / `set_thinking_level` / `set_transport` / `set_steering_mode` / ... | Runtime configuration setters. |
| `extension_ui_response` | Resolve a pending `extension_ui_request` dialog. |
| `shutdown` / `restart` / `prepare_update_restart` | Daemon lifecycle, including drained update handoff. |

Cron/heartbeat management (`cron_add`, `cron_list`, `heartbeats_list`,
`heartbeat_set`, ...) and RLM child control (`cancel_rlm_child`,
`delete_rlm_subagent`, `get_rlm_children`) round out the surface; each has
an entry in `DAEMON_COMMAND_COMPATIBILITY` naming its minimum revision and
capability.

## Worker protocol split

`packages/coding-agent/src/modes/daemon/daemon-worker-protocol.ts` defines
the second hop: supervisor-to-session-worker communication. Each resident
session runs in its own worker process launched with
`--mode daemon --daemon-socket <worker.sock>` and env markers
(`PRIME_AGENT_INTERNAL_DAEMON_WORKER=1`, token, active session id, supervisor
socket, recovery journal, startup gate fd). Worker sockets derive from the
supervisor socket: `<default dir>/worker-<key>-<workerId prefix>.sock`.

- `DaemonWorkerCommand`: `worker_auth` (token + supervisor identity
  handshake), `worker_subscribe` / `worker_unsubscribe` (forwarded session
  events), `worker_sync_agent_peers`, `worker_deliver_message`,
  `worker_passivate_idle_children`, `worker_archive_and_shutdown`,
  and the update triple `worker_prepare_update` / `worker_commit_update` /
  `worker_cancel_update`.
- Frames use `DaemonWorkerFrameHeader` (`kind: "command"` or `"outbound"`
  with `payloadEncoding: jsonl | assistant-delta`) so large payloads move as
  length-delimited sidecar lines.
- Durable state (`DaemonWorkerDescriptor`, v2) persists worker identity,
  tokens, lifecycle (`starting | ready | recovering | stopping | failed`),
  and a reduced create command, letting a replacement supervisor recover
  workers without rebinding their identity.

## Fleet rule

The web stack consumes none of this today. If a sync changes any constant
above, treat it as an adapter-contract event: run
`node scripts/sync-upstream.mjs --apply <tag>`, then `npm install` +
`npm run check`, and review `web/server` against
`web/docs/architecture/fleet-adapter-contract-v1.md` in the same PR.
