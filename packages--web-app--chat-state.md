# Chat state layer

Active contributors: Zachary BENSALEM

The `lib/pi` hooks and reducers hold all browser-side chat state: the message transcript, streaming status, session identity, activity/plan labels, message queues, and session presentation. Transport details live in the [API client layer](packages--web-app--api-client); this page covers what happens to frames once they arrive and how turns are submitted.

## Purpose

- Reduce `ChatStreamEvent` frames from both transports (NDJSON turn stream, SSE push channel) into one consistent `ChatMessage[]` transcript.
- Own turn submission: lazy session creation, optimistic user messages, steer/follow-up queueing during an in-flight turn, and post-turn reconciliation against the canonical transcript.
- Implement plan mode locally: parse plan steps from assistant text, render a `tool-PlanWrite` decision card, and route execute/refine answers back through `sendMessage` without a backend round-trip.
- Recover from failure modes: forbidden (stale) sessions, ring-buffer resync requests, and stream interruption.

## Directory layout

| File | Role |
| --- | --- |
| `web/app/src/lib/pi/chat-stream-state.ts` | Pure reducer `applyChatStreamEvent` + `normalizeSessionMetadata`, `EMPTY_QUEUE_STATE` |
| `web/app/src/lib/pi/chat-message-helpers.ts` | Immutable message/part operations: optimistic messages, text append, tool/payload/reasoning upserts, legacy-thinking strip |
| `web/app/src/lib/pi/use-pi-chat.ts` | `usePiChat`: session lifecycle, SSE subscription, question answers, presentation |
| `web/app/src/lib/pi/use-pi-chat-messaging.ts` | `usePiChatMessaging`: `sendMessage`, `enqueueDuringStream`, stream admission, `reconcileSession` |
| `web/app/src/lib/pi/use-chat-workspace-data.ts` | `useChatWorkspaceData`: top-level glue consumed by `routes/index.tsx` |
| `web/app/src/lib/pi/use-chat-shell-state.ts` | Model/thinking-level selection, right panel, theme, canvas width |
| `web/app/src/lib/pi/use-chat-storage.ts` | localStorage persistence of `ChatSessionMetadata` |
| `web/app/src/lib/pi/plan-state.ts`, `plan-parser.ts`, `plan-presentation.ts`, `use-pi-chat-plan-decisions.ts` | Plan mode state machine, todo extraction, presentation hydration |
| `web/app/src/lib/pi/question-pending.ts`, `use-pending-question-bar.ts` | Pending `tool-Question` detection and composer bar |
| `web/app/src/lib/pi/use-pi-chat-forbidden-session.ts` | Recovery when a stored session is rejected by the runtime |

## Key abstractions

| Abstraction | Shape | Notes |
| --- | --- | --- |
| `ChatStreamSnapshot` | `{ adapterCapabilities?, activityLabel?, messages, planLabel?, presentation?, queue, sessionMetadata }` | The full UI-visible state the reducer operates on |
| `ChatStreamTransition` | `{ assistantId, snapshot }` | `assistantId` tracks the in-flight assistant bubble across frames |
| `applyChatStreamEvent` | `(transition, event) -> transition` | Pure; no I/O; fully unit-tested in `chat-stream-state.test.ts` |
| Stream admission | `StreamAdmission` set in messaging hook | Promise per in-flight stream, resolved on its `start` frame; queued submissions await it |
| `SessionMetadata` | `{ sessionId?, projectId? }` | Normalized (blank fields dropped) and persisted via `persistSession` |
| Plan decision tool call | `toolCallId` prefix `plan-mode-decision` | Synthetic tool identity for the client-side approve/refine/execute card |

## How it works

### The reducer

`applyChatStreamEvent` handles each frame type as an immutable transition:

- `start`: opens a placeholder assistant bubble (id from the frame), stores `adapterCapabilities`, sets `activityLabel` from diagnostics or `sessionReset`, merges `sessionId` into metadata.
- `message`: user frames settle or replace the matching optimistic message; assistant frames go through `reconcileAssistantId`, which renames the in-flight bubble to the mapper-assigned id (e.g. `run-…-a0`) or creates it if missing.
- `delta`: appends text to the reconciled assistant bubble.
- `tool` / `payload`: upserts the part into the bubble by `toolCallId` / part identity, inserted before the text part.
- `reasoning`: applied only when `adapterCapabilities.features` includes `reasoning-summary-v1` (the reasoning-summary capability from the adapter contract); raw `thinking` frames are intentionally ignored and never reach the transcript.
- `state`, `plan`, `compaction`, `retry`: set `activityLabel` / `planLabel` (labels come from `labelForState`).
- `queue`: replaces `{ steering, followUp }`.
- `presentation`: accepted only when its `revision` is strictly newer.
- `done`: strips legacy thinking parts, carries forward already-streamed `tool-FleetReasoning`/`payload` parts when the terminal message is empty, merges the terminal message (donor logic keeps renderable parts from the live bubble), resets queue and activity label, applies terminal presentation if newer, clears `assistantId`. A `done` with `sessionReset` is a reconnect marker and passes through untouched.

`replaceOrAppendInFlight` matches by the terminal message id first, then by `assistantId`, and never replaces a prior turn.

### Turn submission

```mermaid
graph TD
    Composer["ChatPanel onSend"] -->|text + attachments| Send["sendMessage"]
    Send -->|status busy| Enqueue["enqueueDuringStream (steer / followUp)"]
    Send -->|idle| Optimistic["append optimistic user message"]
    Optimistic --> Ensure["ensureSession (lazy createSession)"]
    Ensure --> Stream["chatClient.streamMessage POST /api/chat"]
    Stream -->|frame| Reduce["applyChatStreamEvent"]
    Reduce --> SetState["setMessagesSynced + labels"]
    Stream -->|terminal done| Reconcile["reconcileSession GET /api/chat/session"]
    Reconcile -->|canonical transcript| SetState
    Enqueue -->|queue frame| QueueState["steering / followUp badges"]
```

Details worth knowing:

- **Refs plus synced setters.** Every piece of state mirrored into refs (`messagesRef`, `sessionMetadataRef`, `statusRef`, …) is updated through `set*Synced` callbacks that write the ref and the state together, so async continuations never read stale closures.
- **Lazy session creation.** The first send without a session calls `createSession` through an in-flight memo (`sessionCreatePromiseRef`) so concurrent sends cannot both create sessions.
- **Admission.** `sendMessage` registers a `StreamAdmission` for the session; queued submissions await the matching admission promise before posting, and `stop()` rejects outstanding admissions.
- **Steer vs follow-up.** Enter during a stream steers the current turn; Alt+Enter queues a follow-up. Both go through `enqueueDuringStream`, which chains submissions on `queuedSubmissionTailRef`, posts with `streamingBehavior`, and waits for the `queue` frame. Session-command responses (`requestKind: "session-command"`) settle the optimistic user message locally without touching the main-turn reducer.
- **Reconcile after done.** When the stream ends, `reconcileSession` refetches the session and replaces the transcript with the canonical one (hydrating plan presentations), unless the fresh snapshot is empty while the live stream already shows an answer. Status returns to `ready` only when a terminal `done` was seen or the session is no longer running.

### SSE subscription

`usePiChat` opens one `EventSource` per visible `sessionId` at `GET /api/chat/events?sessionId=…&lastEventId=…`. The cursor persists in `sessionStorage` (`pi:sse:last-event-id:<id>`), so reloads resume without a server round-trip; because a new `EventSource` does not send `Last-Event-ID`, the stored cursor is also passed as a query param. Reconnect is manual with a 2s timer. While `status` is `streaming` or `submitted` the handler ignores frames (NDJSON is authoritative); otherwise it applies: `presentation` (revision-gated), `connected` (re-advertises adapter capabilities), `reasoning` (capability-gated), out-of-turn `tool-Question` (appended as a new assistant message when the `toolCallId` is unknown), `state: agent_settled` (triggers a full `loadSession` resync), and `queue` frames.

### Plan mode

Plan mode is a client-side state machine over the normal turn transport:

1. A `done` frame for a `mode: "plan"` turn has its assistant text parsed by `plan-parser.ts` (`extractTodoItems`: a `Plan:` section or, when headerless, at least two numbered steps; `cleanStepText` strips markdown emphasis and leading verbs).
2. If steps were found, `plan-state.ts` builds a `tool-PlanWrite` part with `pendingDecision: true` and a `plan-mode-decision-<assistantId>` toolCallId, and `upsertPlanPresentation` persists it via PUT so reloads can hydrate it back (`hydratePlanPresentationMessages`).
3. `use-pi-chat-plan-decisions.ts` enhances the rendered message with an answer handler. Answering "execute" locally flips the card to executing, sends `"Execute the approved plan."` as an agent turn with `planAction: "execute"`, then clears the persisted executing flag once the run settles; "refine" (or free text) sends a plan-mode refinement turn. None of this calls `/api/chat/question`; only real `tool-Question` dialogs do.
4. During execution, `updatePlanExecutionProgress` marks steps completed from assistant text and completes the plan when all todos are done.

### Questions and recovery

`question-pending.ts` treats a `tool-Question` part as pending until its state is `output-available`/`output-error` or its output carries an answer; `use-pending-question-bar.ts` turns the newest pending question into the composer's question bar. Forbidden-session recovery (`use-pi-chat-forbidden-session.ts`) fires when any response body contains `"Session belongs to another user"` (typically a stale session id after a daemon restart): it clears local state, creates a fresh session, and notifies.

### Workspace glue

`useChatWorkspaceData` composes everything for `routes/index.tsx`: React Query data (models, providers, projects, resources, commands, settings, workspace tree), `useChatShellState` (model key with availability fallback, thinking level clamped to the selected model's levels, right panel, theme, resizable resource canvas), `usePiChat`, attachment handling (upload flow, workspace `@` references, clearing on session/project switch via `pending-attachment-lifecycle.ts`), project CRUD and selection, slash actions, input suggestions and the session label (`use-chat-view.ts`: label precedence is `presentation.sessionName`, then session title, then last user message text). `useChatStorage` persists session metadata to `localStorage` key `fleet-prime:v1:chat-session`, zod-validated with a legacy-key migration.

## Integration points

- Transport and validation: [API client layer](packages--web-app--api-client).
- Frame definitions, capabilities, presentation types: [Web protocol](packages--web-protocol).
- Server-side frame production and ring-buffer replay: [Web server](packages--web-server) and [Streaming chat](features--streaming-chat).
- Slash command dispatch feeding `sendMessage`/local echoes: [Slash commands](features--slash-commands).
- Panels consuming `presentation`, workspace tree, and suggestions: [Workspace browsing](features--workspace-browsing), [Session presentation](features--session-presentation).
- Components rendered from this state: [Web design](packages--web-design).

## Key source files

| File | Lines | Role |
| --- | --- | --- |
| `web/app/src/lib/pi/chat-stream-state.ts` | 376 | Reducer for all frame types |
| `web/app/src/lib/pi/chat-message-helpers.ts` | 153 | Immutable transcript operations |
| `web/app/src/lib/pi/use-pi-chat.ts` | 741 | Orchestrator + SSE effect |
| `web/app/src/lib/pi/use-pi-chat-messaging.ts` | 604 | Turn submission, admission, queueing |
| `web/app/src/lib/pi/use-chat-workspace-data.ts` | 635 | Workspace glue |
| `web/app/src/lib/pi/plan-state.ts` | 291 | Plan mode state machine |
| `web/app/src/lib/pi/plan-parser.ts` | 91 | Todo extraction from assistant text |
| `web/app/src/lib/pi/plan-presentation.ts` | 45 | Plan presentation hydration and lookup |
| `web/app/src/lib/pi/use-pi-chat-plan-decisions.ts` | 117 | Decision card enhancement and resolution |
| `web/app/src/lib/pi/use-chat-shell-state.ts` | 234 | Model/panel/theme shell state |
| `web/app/src/lib/pi/use-chat-storage.ts` | 76 | Session metadata persistence |
| `web/app/src/lib/pi/chat-stream-state.test.ts` | 473 | Reducer test suite |

## Entry points for modification

- New frame type or behavior change: add the branch in `applyChatStreamEvent`, mirror the protocol schema, extend `chat-stream-state.test.ts`.
- Change submit semantics (steer/follow-up rules, optimistic messages): `use-pi-chat-messaging.ts`; admission and queue chaining logic is local to that file.
- Change plan card UX logic: `plan-state.ts` (state machine) and `use-pi-chat-plan-decisions.ts` (message enhancement); rendering lives in [Web design](packages--web-design).
- Change what persists across reloads: `use-chat-storage.ts` for session metadata, plan presentation PUT for plan cards, `sessionStorage` SSE cursor in `use-pi-chat.ts`.
