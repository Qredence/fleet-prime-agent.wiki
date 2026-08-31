# prime-bridge: the session coordinator

## Active contributors

- Zachary BENSALEM

## Purpose

`PrimeBridge` (`web/server/src/prime-bridge.ts`) is the central server-side session coordinator. It is the translation layer between HTTP handlers and the daemon-backed engine seam: handlers call synchronous-looking bridge methods, the bridge drives `AgentConnection` instances (one per session), and it fans every resulting `ChatStreamEvent` frame out to the ring buffer (SSE replay) and to live stream listeners (NDJSON turn responses).

It owns exactly four concerns:

- daemon-backed `AgentConnection` instances keyed by the persisted `sessionId` (as `BridgeSession` records);
- the `PendingDialogRegistry` for extension UI questions and the web `ExtensionUIContext` port;
- Fleet-only presentation sidecars (`PrimeAgentSessionPresentation`) and the managed plan presentation sidecar lifecycle;
- the kernel readiness gate for the managed IPython kernel.

No HTTP, no React — pure TypeScript. HTTP handlers are its only callers.

## Key abstractions

- `PrimeBridge` — the class; constructed once by `getBridge()`.
- `BridgeSession` — per-session record: `sessionId`, `projectId`, `cwd`, `sessionPath`, `connection`, `mapperState`, `uiContext`, cached `isStreaming`, plus the daemon-specific `setOpenUIPrompt` / `terminate` / `deleteSessionFile` callbacks.
- `WebAgentConnection` / `WebAgentConnectionFactory` — injectable seam; production uses `createDaemonWebAgentConnection` from [daemon-runtime](packages--web-server--daemon-runtime), tests use `createInProcessTestAgentConnection`.
- `createWebUIContext` — thin `ExtensionUIContext` exposing only `select` / `confirm` / `input` / `notify` / `setStatus`; a `Proxy` throws `Not available in the web UI` for every other terminal-only method.
- `PendingDialogRegistry` — dialog promises with 60s default timeout, decoupled from SSE connections.
- `RingBuffer` — per-session replay memory fed by `#dispatch`.
- `BridgeSessionCache` — cached `sessionName`, `thinkingLevel`, `serviceTier`, `systemPrompt`, `contextUsage`, tree, and `isStreaming`, refreshed on `session_replaced` / `session_resynced`.
- `OpenUIPromptSessionState` — per-session OpenUI prompt toggle (`enabled`, `mode`, `artifact`, built by `buildOpenUIPrompt`).
- `ForkSessionResult`, `CreateSessionOptions`, `PrimeBridgeOptions` — the public option/result types (options include the test seams `connectionFactory`, `sessionLister`, `sessionFileDeleter`).

## How it works

### Registration and streaming handoff

Every session the bridge owns — created, resumed, or forked — passes through `#registerConnection`, which is the heart of the streaming handoff:

1. Read connection state, resolve the persisted `sessionPath` (`fallbackSessionPath` synthesizes `<sessionDir>/<sessionId>.jsonl` when the daemon omits it), and assign the session to a project via `getPrimeConfig().projectRegistry`.
2. Bind the web `ExtensionUIContext` (`webAgent.bindUiContext`).
3. Build the mapper state: hydrate messages, `refreshCache`, and load the persisted presentation sidecar (`loadManagedPrimePresentation`) so restored sessions keep their artifact cards.
4. Subscribe to `AgentConnectionEvent`. Each event goes through `mapAgentConnectionEvent` (see [event-mapper](packages--web-server--event-mapper)); emitted `presentation` frames trigger a serialized sidecar write (`#persistPresentation`), and every frame is passed to `#dispatch`.
5. Pre-create the session's `RingBuffer` so SSE can attach safely.

`#dispatch` stamps a session id onto bare `done` frames, pushes into the ring buffer, and calls every registered listener. `POST /api/chat`'s `ReadableStream` and `GET /api/chat/events` both consume through this one fan-out point: the turn stream filters by session id and closes on the terminal `done`/`error` frame, while the SSE route replays from the buffer.

```mermaid
sequenceDiagram
    participant H as HTTP handler
    participant B as PrimeBridge
    participant C as AgentConnection (daemon worker)
    participant M as mapAgentConnectionEvent
    participant RB as RingBuffer
    participant L as stream listeners (NDJSON + SSE)

    H->>B: createSession / resumeSessionById
    B->>C: daemon create + attach
    B->>B: #registerConnection (bind UI, subscribe, sidecar load)
    H->>B: prompt(sessionId, text, options)
    B->>C: promptAndWait(text, queueIfBusy)
    C-->>B: AgentConnectionEvent stream
    B->>M: mapAgentConnectionEvent(state, event)
    M-->>B: ChatStreamEvent frames
    B->>RB: push frame
    B->>L: listener(sessionId, frame)
    L-->>H: NDJSON frames, terminal done
    H->>B: answerDialog (POST /api/chat/question)
    B->>C: respondToExtensionUiRequest
```

### Request routing surface

Handlers route into these bridge methods:

- Lifecycle: `createSession`, `resumeSessionByPath`, `resumeSessionById`, `getSession`, `listSessions`, `deleteSession`, `getMessages`, `getPresentation`.
- Turns: `prompt`, `steer`, `followUp`, `abort`, `setModel`, `setThinkingLevel`.
- Dialogs: `answerDialog`, `pendingDialogsFor`.
- Slash-command parity (TUI parity surface): `getContextUsage`, `getSystemPrompt`, `setSessionName` / `getSessionName`, `exportSession` (HTML default, JSONL for `.jsonl` paths), `reloadResources`, `navigateTree` / `getSessionTree`, `forkSession` / `forkSessionIntoProject`.
- Streaming and health: `replaySince`, `addEventListener`, `ensureKernelReady`, `kernelReadyState`.
- Artifacts: `upsertPresentationArtifact` (idempotent upsert used by the OpenUI artifact PUT).

### Command construction and response/error mapping

`prompt` is where requests become engine commands:

- `parseBackendSessionCommand` recognizes the four upstream session commands (`/compact`, `/refine`, `/goal`, `/autonomous`) so they execute through `connection.promptAndWait` and, when queued behind an active turn, `waitForIdle()` guarantees the HTTP stream emits its terminal frame after the command actually ran.
- OpenUI prompt state changes are serialized through `#scheduleOpenUIPromptState` (a per-session transition queue): applied before the prompt when idle, deferred to the next safe boundary when streaming, because the daemon protocol pins `appendSystemPrompt` at worker creation.
- The prompt itself is one call: `connection.promptAndWait(text, { images, streamingBehavior, queueIfBusy: true })`.

Errors surface in two shapes. Transport-level failures become `FleetErrorEnvelope` JSON via `wrapApiHandler` (daemon disconnects map to `NETWORK_DISCONNECTED`). Stream-level failures become `error` frames: the turn stream writes `chatErrorEnvelope(error)` into the NDJSON body, and the mapper attaches envelopes to tool results (`createFleetErrorEnvelope` in [event-mapper](packages--web-server--event-mapper)). Two shape-matches keep bad states friendly: `SESSION_NOT_RESUMABLE_PATTERNS` turns unresumable transcripts into "unknown session" (HTTP 404) instead of a 500, and `isUnresolvedPlaceholderModel` skips carrying the engine's `unknown/unknown` model into a fork.

### Dialogs from the daemon

`#handleDaemonExtensionUiRequest` handles `extension_ui_request` events when no UI context was bound: `notify`/`setStatus` become `state` frames; `select`/`confirm`/`input`/`questions` (and `editor`, treated as input) open a `PendingDialogRegistry` entry, emit a `tool-Question` signal frame, and route the browser's answer back via `connection.respondToExtensionUiRequest` (cancelling on timeout or failure). When the UI context is bound (daemon path binds it), the same dialog primitives are served by `createWebUIContext`, which goes through the same registry. `answerDialog` maps `ChatQuestionAnswer` kinds (`skip`, `questions`, `single`, `multi`, `text`) onto registry answers.

### Forks and session deletion

- `forkSession(sessionId, entryId, position)` mirrors the upstream runtime fork: resolve the tree entry, open a side `SessionManager` on the source transcript, `createBranchedSession(targetLeafId)` (or a fresh session parented on the source when nothing is recorded), `flushNow()` so a user-only fork is durable before the daemon becomes the sole writer, then build a new daemon connection carrying the source's model/thinking/service tier, and copy plan presentations whose `${sessionId}-mN` ids still exist in the fork.
- `forkSessionIntoProject` uses `SessionManager.forkFrom` into the target project's session directory; used by cross-project session copies and by `resumeSessionById` when a requested project differs from the session's current one.
- `deleteSession` bumps the presentation generation so in-flight sidecar writes stop, cancels all dialogs with reason `server-shutdown` (turn aborts use `user-abort`), aborts the turn, terminates the daemon worker (`kill`), deletes the persisted session through the daemon catalog, disposes the connection, removes ring buffers/caches, and deletes managed attachments and plan presentations. A listed-but-unresumable transcript is deleted directly through `deleteDaemonSavedSession` so a broken entry can never become undeletable.

### Presentation sidecar durability

`#persistPresentation` chains writes per session (`#presentationWrites`) with a generation counter (`#presentationGenerations`) that session deletion bumps, so a stale write can never resurrect a deleted session's sidecar. The first write failure per session emits a one-time `state` frame warning that Fleet session details could not be saved — the transcript itself is safe in the daemon. Compaction and tree navigation intentionally invalidate plan sidecar records (`deleteManagedPlanPresentationsForSession`) because compaction rewrites the positional `${sessionId}-mN` ids the records key on.

## Integration points

- [HTTP handlers](packages--web-server--http-handlers) — the only callers of the bridge, all imported from `getBridge()`.
- [daemon-runtime](packages--web-server--daemon-runtime) — supplies the production `connectionFactory`, `sessionLister`, and `sessionFileDeleter`.
- [event-mapper](packages--web-server--event-mapper) — `createEventMapperState` / `mapAgentConnectionEvent` per registered session.
- [chat protocol](packages--web-protocol) — `ChatStreamEvent` frames dispatched outward; `ChatQuestionAnswer` coming in.
- [streaming chat](features--streaming-chat) — the NDJSON + SSE consumption of the bridge's fan-out.
- [session presentation](features--session-presentation) — the sidecar format this bridge persists and emits.
- [projects and sessions](features--projects-and-sessions) — project assignment on register, fork-into-project, unassign on delete.
- [managed kernels](features--managed-kernels) — `ensureKernelReady` gate over `IpythonKernelProvisioner`.

## Entry points for modification

- Adding a session-level action: add a method near the "Session actions" section, keep it synchronous from the handler's perspective, and reuse `#requireSession` for the unknown-session error contract.
- Changing what happens on connection events: the `subscribe` callback inside `#registerConnection` (cache refresh, `isStreaming` tracking, compaction invalidation, `PRIME_BRIDGE_DEBUG=1` stderr tracing).
- Dialog behavior: `createWebUIContext` + `#handleDaemonExtensionUiRequest` + `PendingDialogRegistry` options (`dialogTimeoutMs`).
- Fork semantics: `forkSession` / `forkSessionIntoProject`; both must keep the plan presentation copy step.
- Test doubles: `PrimeBridgeOptions` seams (`connectionFactory`, `sessionLister`, `sessionFileDeleter`, `writePresentation`) — production always uses the shared daemon.

## Key source files

| File | Purpose |
| --- | --- |
| `web/server/src/prime-bridge.ts` | The `PrimeBridge` coordinator, `BridgeSession`, web UI context, fork/delete logic. |
| `web/server/src/pending-dialogs.ts` | `PendingDialogRegistry`: open/answer/cancel dialog promises with timeout frames. |
| `web/server/src/daemon-runtime.ts` | The `WebAgentConnection` factory and daemon reconfiguration the bridge holds. |
| `web/server/src/event-mapper.ts` | Event-to-frame translation invoked by the bridge's subscription. |
| `web/server/src/prime-agent-presentation.ts` | Sidecar load/write, `stablePresentationId`, `upsertArtifact`. |
| `web/server/src/managed-plan-presentations.ts` | Plan sidecar load/upsert/delete/fork-copy. |
| `web/server/src/managed-attachments.ts` | Attachment storage the bridge's sessions reference. |
| `web/server/src/session-commands.ts` | `parseBackendSessionCommand` / `sessionCommandResultText`. |
| `web/server/src/singleton.ts` | `getBridge()` and test reset/set helpers. |
