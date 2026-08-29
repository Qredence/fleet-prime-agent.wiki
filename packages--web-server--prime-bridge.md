# PrimeBridge

Active contributors: Zachary BENSALEM

`PrimeBridge` (`web/server/src/prime-bridge.ts`, 1403 lines) is the central
server-side session coordinator. Every HTTP handler in
[web server](packages--web-server) reaches the Prime Agent runtime through the single
bridge instance created by `getBridge()` in `web/server/src/singleton.ts`
(pinned on `globalThis` so Vite SSR HMR restarts cannot drop live sessions,
open dialog promises, or NDJSON subscriptions).

The bridge is a headless client of the public `AgentConnection` seam. The
daemon is the sole active session writer; the bridge never writes transcripts
itself. No HTTP, no React: pure TypeScript.

## Purpose

- Keep one daemon-backed `AgentConnection` per persisted `sessionId` in an
  in-memory registry.
- Dispatch every mapped frame to the per-session [ring buffer](packages--web-server)
  (SSE replay source) and to live HTTP listeners (NDJSON turn streams).
- Wire the web dialog registry
  (`web/server/src/pending-dialogs.ts`) into both in-process
  `ExtensionUIContext` dialogs and serialized daemon `extension_ui_request`
  events.
- Own Fleet-only side state: session presentation persistence, kernel
  readiness gate, and per-session OpenUI prompt state.

## Key abstractions

| Name | File path | Description |
| --- | --- | --- |
| `PrimeBridge` | `web/server/src/prime-bridge.ts` | Class holding sessions, listeners, ring buffers, dialogs, caches, kernel state |
| `BridgeSession` | `web/server/src/prime-bridge.ts` | Per-session record: connection, sessionId/cwd/sessionPath/projectId, mapper state, UI context, optional connection ops |
| `BridgeSessionCache` | `web/server/src/prime-bridge.ts` | Sync snapshot (name, thinking level, service tier, system prompt, context usage, tree, isStreaming) behind the sync bridge getters |
| `createWebUIContext` | `web/server/src/prime-bridge.ts` | `ExtensionUIContext` implementing select/confirm/input/notify/setStatus over `PendingDialogRegistry`; a `Proxy` throws for terminal-only methods |
| `PendingDialogRegistry` | `web/server/src/pending-dialogs.ts` | Dialog promises keyed by `sessionId + toolCallId` with 60s auto-cancel |
| `RingBuffer` | `web/server/src/ring-buffer.ts` | Seq-numbered frame buffer (default capacity 500) for `Last-Event-ID` replay |
| `OpenUIPromptSessionState` | `web/server/src/prime-bridge.ts` | Per-session `{enabled, mode, artifact, prompt}` built by `buildOpenUIPrompt` from web-protocol |
| `IpythonKernelProvisioner` | upstream `prime-agent` | Used by the kernel readiness gate, one promise per cwd |
| `PrimeBridgeOptions` | `web/server/src/prime-bridge.ts` | Constructor knobs including the test seams `connectionFactory`, `sessionLister`, `writePresentation` |

## Session registry

`#sessions` maps `sessionId → BridgeSession`. A `BridgeSession` carries:

- `connection: AgentConnection` — the only runtime entry point the bridge
  routes through; production connections come from
  [daemon-runtime](packages--web-server--daemon-runtime), test connections from
  `web/server/src/in-process-test-connection.ts`.
- `sessionPath` — resolved transcript path (`state.sessionFile`, a hint, or
  `sessionDirectoryForCwd(cwd)/<sessionId>.jsonl`).
- `projectId` — assigned through `ProjectRegistry` at registration time.
- `mapperState` — the per-session `EventMapperState` consumed by the
  [event mapper](packages--web-server--event-mapper).
- `openUIPrompt` — the current OpenUI prompt state.
- Optional connection-level ops forwarded from the factory:
  `setOpenUIPrompt`, `terminate`, `deleteSessionFile`.
- `isStreaming` — a mutable flag kept in sync from `agent_start`/`turn_start`
  (true) and `agent_end`/`turn_end` (false) events; used by synchronous HTTP
  admission helpers.

`#registerConnection` is the single registration path for create, resume, and
fork. It: reads initial state and messages, refreshes the cache, loads any
persisted presentation, builds the mapper state, binds the web UI context,
subscribes to connection events, pre-creates the ring buffer, and persists the
initial presentation.

### Resume and cold paths

- `resumeSessionByPath` reuses a live session owning the same resolved path,
  validates the transcript exists, and rejects paths outside
  `sessionDirectoryForCwd(...)` before asking the connection factory.
- `resumeSessionById` lists daemon sessions, resumes by file, and forks the
  session into a different project when a `requestedProjectId` does not match
  the session's recorded project.
- `getMessages` reads live messages from the connection or, for cold
  sessions, reconstructs them via `SessionManager.openAsync` +
  `buildSessionContext()`, then hydrates through
  `toChatMessagesFromAgentMessages`.
- `deleteSession` drains pending presentation writes, cancels dialogs,
  aborts, terminates the daemon worker, deletes the saved session (daemon
  catalog first), disposes the connection, and removes managed attachments,
  plan presentations, and the project assignment.

## Frame dispatch

`#dispatch(sessionId, frame)` is the only frame fan-out point:

1. Backfills `sessionId` on `done` frames that lack one.
2. Pushes the frame into the session's ring buffer (created lazily).
3. Invokes every registered listener (`addEventListener`), which is how the
   NDJSON turn stream in `handleChatPost` and the SSE loop in
   `handleChatEventsGet` receive frames.

```mermaid
graph LR
    D[daemon connection events] -->|subscribe| SUB[connection listener]
    SUB -->|extension_ui_request| DLG[#handleDaemonExtensionUiRequest]
    SUB -->|mapAgentConnectionEvent| M[event-mapper]
    M -->|ChatStreamEvent frames| DISP[#dispatch]
    DLG -->|tool-Question signal frames| DISP
    DISP -->|push| RB[RingBuffer seq frames]
    DISP -->|notify| L[bridge listeners]
    L -->|turn frames| POST[POST /api/chat NDJSON]
    RB -->|Last-Event-ID replay| SSE[GET /api/chat/events SSE]
    L -->|out-of-turn pushes| SSE
```

The connection subscription also performs bridge-level bookkeeping before
mapping:

- `extension_ui_request` on connections without a `bindUiContext` goes to
  `#handleDaemonExtensionUiRequest` (daemon dialogs, below).
- `compaction_end` deletes managed plan presentations, because compaction
  shifts the positional `${sessionId}-mN` ids those sidecars key on.
- `session_replaced` / `session_resynced` refresh `BridgeSessionCache` and
  sync `isStreaming`.

## Dialog wiring

Two dialog sources converge on `PendingDialogRegistry`:

**In-process UI context.** `createWebUIContext` implements
`select`/`confirm`/`input` by opening a registry dialog with a fresh
`toolCallId` and a `tool-Question` signal frame; `notify` and `setStatus`
become `state` frames. Every other `ExtensionUIContext` member hits a
`Proxy` trap that throws "Not available in the web UI". The registry promise
resolves only when `answerDialog` or `cancel` is called, so agent awaits are
decoupled from SSE connection lifetimes.

**Daemon extension requests.** `#handleDaemonExtensionUiRequest` normalizes
serialized daemon requests: `notify`/`setStatus` become `state` frames
directly; `select`/`confirm`/`input`/`questions`/`ask_question` open a
registry dialog keyed by the daemon request id, using
`normalizeDaemonQuestions` from the [event mapper](packages--web-server--event-mapper) for the
question payloads. When the dialog settles, the bridge calls
`connection.respondToExtensionUiRequest(id, {value|confirmed|cancelled})`,
mapping the answer shape (`choice`, `choices`, `text`, `{answers}`) back to
the daemon protocol.

`answerDialog(sessionId, toolCallId, answer)` is the HTTP side
(`POST /api/chat/question`): `skip` cancels, `questions`/`single`/`multi`/
`text` resolve with the corresponding shape, and unknown shapes cancel so the
agent loop sees a cancelled dialog rather than hanging.

## Kernel readiness gate

`ensureKernelReady(cwd)` races `IpythonKernelProvisioner(cwd).ensure()`
against a 30s timeout (constructor option `kernelTimeoutMs`), one promise per
resolved cwd. Results are mirrored into `#kernelStateByCwd`
(`{ok: true}` or `{ok: false, reason}`), which `GET /api/health` reports.
`createSession` and `handleChatNewPost` prewarm the kernel fire-and-forget;
session creation never blocks on it, and failures surface on first tool use.

## Session presentation persistence

The bridge persists `PrimeAgentSessionPresentation` (web-protocol type) to
`session-artifacts/<sessionId>/presentation.json` next to the transcript
store, using `writeManagedPrimePresentation` from
`web/server/src/prime-agent-presentation.ts`.

- `#persistPresentation` serializes writes per session through a promise
  chain guarded by a generation counter: stale writes (session path changed
  or generation bumped, e.g. by `deleteSession`) are skipped.
- Persistence failures emit one `state` frame per session warning that Fleet
  details could not be saved; the transcript itself is unaffected.
- `upsertPresentationArtifact` is the idempotent HTTP entry for durable
  artifacts (OpenUI HTML from `PUT /api/chat/openui-artifact`): same artifact
  content short-circuits, otherwise it bumps `revision`, persists, and
  dispatches a `presentation` frame.
- `initialPresentationForSession` rebuilds `userBash` entries plus matching
  bash artifacts from persisted `bashExecution` transcript messages when no
  saved presentation exists, using deterministic ids from
  `stablePresentationId`.

## OpenUI prompt state

Each session tracks `OpenUIPromptSessionState`
(`{enabled, mode, artifact, prompt}`). The mode resolves from the chat mode
and plan action: `execute` → `plan-execution`, `refine` → `plan`, otherwise
the requested mode or `agent`. `prompt(text, ...)` compares the requested
state against the session state and, when it changed, awaits
`#scheduleOpenUIPromptState` — a per-session promise chain that applies the
reconfiguration at an idle boundary. Applying the state calls the
connection-level `setOpenUIPrompt` (daemon connections reopen the worker;
the test adapter mutates `appendSystemPrompt` in place) and rewrites the
cached system prompt so `/system-prompt` reflects the active prompt text.

## Synchronous surface and caches

`AgentConnection` is async, but several handlers need synchronous answers
(admission checks, `/context`, `/system-prompt`, `/name`). `#caches` holds a
`BridgeSessionCache` per session, refreshed by `refreshCache`
(`getState` + `getSystemPrompt` + `getSessionStats` + `getSessionTree` in
parallel) at registration and on every `session_replaced`/`session_resynced`.
`setSessionName` updates the cache immediately and pushes the name to the
connection fire-and-forget.

## Forking

`forkSession(sessionId, entryId, position)` mirrors the TUI's runtime fork
without in-place replacement: the source stays live in `#sessions` and the fork
registers under its new id. Flow:

1. `waitForIdle` on the source, resolve the entry from `getSessionTree`
   (`before` needs a user-message entry and captures its text; `at` uses the
   entry itself as the target leaf).
2. Open a side `SessionManager` on the source transcript and
   `createBranchedSession(targetLeafId)` (or create a fresh session parented
   on the source when no entries exist), then `flushNow()` so the fork is
   durable before daemon handoff.
3. Open a connection over the forked path, carry model/thinking/service-tier
   (skipping the `unknown/unknown` placeholder model, which would make
   `setModel` throw), and register it.
4. Copy managed plan presentations with rewritten positional message ids.

`forkSessionIntoProject` forks a full persisted history into another
registered project's cwd/session store via `SessionManager.forkFrom`, carries
model state, copies the presentation, and returns the new session id.

## Slash-command surface

TUI parity methods used by `POST /api/chat/command`:
`getContextUsage`, `getSystemPrompt`, `setSessionName`/`getSessionName`,
`exportSession` (HTML default, JSONL when the path ends in `.jsonl`),
`reloadResources`, `navigateTree` (also invalidates plan sidecars),
`getSessionTree`. Backend session commands sent through `prompt`
(`/compact`, `/refine`, `/goal`, `/autonomous`) are parsed by
`web/server/src/session-commands.ts` and executed by the upstream session.

## Integration points

- [HTTP handlers](packages--web-server--http-handlers) — the only callers.
- [Event mapper](packages--web-server--event-mapper) — `mapAgentConnectionEvent` runs inside the
  subscription; the bridge persists any emitted `presentation` frame.
- [Daemon runtime](packages--web-server--daemon-runtime) — production `connectionFactory`;
  tests inject `createInProcessTestAgentConnection` or fakes via
  `PrimeBridgeOptions.connectionFactory` and `sessionLister`.
- [Web protocol](packages--web-protocol) — `ChatStreamEvent`, `ChatMessage`,
  presentation types, `buildOpenUIPrompt`.

## Entry points for modification

- New bridge-level session action: add a method on `PrimeBridge`, expose it
  through a handler, and cover it in
  `web/server/src/__tests__/prime-bridge.test.ts` (703 lines; uses the
  in-process test adapter, no real providers).
- New dialog kind: extend `PendingDialog.kind`, `createWebUIContext`, and the
  daemon request switch in `#handleDaemonExtensionUiRequest`.
- New sidecar state: persist through `#persistPresentation` (generation-
  guarded) rather than ad-hoc file writes.
- Debugging: `PRIME_BRIDGE_DEBUG=1` writes connection events and prompt
  admission to stderr.

## Key source files

| File | Notes |
| --- | --- |
| `web/server/src/prime-bridge.ts` | The bridge itself |
| `web/server/src/singleton.ts` | `getBridge()` / `setBridgeForTests` / `resetBridgeForTests` |
| `web/server/src/pending-dialogs.ts` | Dialog registry with timeout auto-cancel |
| `web/server/src/ring-buffer.ts` | Frame buffer backing SSE replay |
| `web/server/src/prime-agent-presentation.ts` | `presentation.json` read/write + stable ids |
| `web/server/src/managed-plan-presentations.ts` | Plan sidecar load/upsert/fork-copy |
| `web/server/src/session-commands.ts` | Backend session command parsing |
| `web/server/src/__tests__/prime-bridge.test.ts` | Bridge parity suite |
| `web/server/src/__tests__/pending-dialogs.test.ts` | Dialog registry suite |

Back to [web server](packages--web-server). See also
[streaming chat](features--streaming-chat) for browser-side frame
consumption.
