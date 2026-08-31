# Client chat state

Active contributors: Zachary BENSALEM

The client's chat state is deliberately split: server-cached catalog data lives in TanStack Query, the conversation lives in a dedicated hook cluster, and shell UI state (panels, models, theme) lives in its own hook. This page explains those layers and how `ChatStreamEvent` frames accumulate into the transcript the user sees.

## Purpose

- Own the in-memory conversation: messages, status, activity label, queue, session presentation, and the active session metadata.
- Drive turn transport: send, steer (Enter mid-turn), queue follow-ups (Alt+Enter), stop, reconcile with the server transcript after each turn.
- Keep a per-session SSE side channel alive for out-of-turn pushes (pending questions, presentation snapshots, settled-state resyncs).
- Provide the shell view model that `ChatWorkspaceShell` renders: sidebar data, composer inputs, panel contexts, dialogs.

## Key abstractions

- `usePiChat` (`web/app/src/lib/pi/use-pi-chat.ts`) — the conversation store: `messages`, `status`, `error`, `sessionMetadata`, `sessions`, `activityLabel`, `planLabel`, `queue`, `presentation`, plus session lifecycle actions (`startNewSession`, `resumeSession`, `switchProject`, `deleteSession`, `stop`) and `sendMessage`/`answerQuestion`.
- `usePiChatMessaging` (`web/app/src/lib/pi/use-pi-chat-messaging.ts`) — the turn transport: optimistic user messages, lazy `ensureSession`, stream admission, steering/queueing, and post-turn reconciliation.
- `applyChatStreamEvent` (`web/app/src/lib/pi/chat-stream-state.ts`) — pure reducer from `(transition, ChatStreamEvent)` to a new `ChatStreamTransition` (`assistantId` cursor + `ChatStreamSnapshot`).
- `useChatShellState` (`web/app/src/lib/pi/use-chat-shell-state.ts`) — model key, thinking level, right panel, selected artifact/workspace path, command palette, theme, resource canvas width.
- `useChatWorkspaceData` (`web/app/src/lib/pi/use-chat-workspace-data.ts`) — composes everything into the `session` / `conversation` / `composer` / `panels` / `dialogs` / `chrome` object consumed by the shell.
- `useChatStorage` (`web/app/src/lib/pi/use-chat-storage.ts`) — persists `ChatSessionMetadata` to `localStorage` under `fleet-prime:v1:chat-session` (legacy `fleet-prime:v1:chat-sessions` also read; both cleared by `clearBrowserChatSessions` on sign-out).
- Sidebar model — pure helpers in `web/design/src/components/product/fleet-pi/session-sidebar-model.ts` and the view model hook `useFleetSessionSidebarViewModel` in `web/design/src/components/product/fleet-pi/session-sidebar/view-model.tsx`.

## How it works

### State layers

1. **Catalog cache** (TanStack Query): models, providers, resources, commands, settings, workspace tree, projects — see [the typed HTTP/SSE client](packages--web-app--api-client).
2. **Conversation** (`usePiChat`): React state mirrored into refs (`messagesRef`, `sessionMetadataRef`, `queueRef`, …) with synced setters, so stream callbacks always read fresh values without re-subscribing. The messaging sub-hook receives only refs and setters.
3. **Shell UI** (`useChatShellState`): selection and preferences; theme applies via `applyThemePreference` with a `prefers-color-scheme` listener for `system`; the right panel remembers the last non-null panel for reopen, and closing it clears the selected workspace path.

`useChatWorkspaceData` wires the layers together: it derives `activeProjectId` from stored metadata (falling back to the first project), feeds `useChatShellState`, consumes `usePiChat`, and exposes grouped callbacks — project/session actions that also clear pending attachments via `pending-attachment-lifecycle.ts`, composer state (models, slash commands from `slash-commands.ts` via `use-local-slash-actions.ts`, attachment lists, workspace references from `workspace-suggestions.ts`), and the three right-panel context slices from `use-right-panel-context-value.ts`.

### Stream events to UI state

The NDJSON turn stream is authoritative while a turn runs. `usePiChatMessaging.handleStreamEvent` feeds every frame from the POST stream into the reducer; only frames whose `streamSessionId` matches the visible session mutate state (a background session's `done` just refreshes the session list).

```mermaid
sequenceDiagram
    participant S as web/server (NDJSON)
    participant M as usePiChatMessaging
    participant R as applyChatStreamEvent
    participant P as usePiChat state
    participant U as FleetPiAgentChat (web/design)
    S-->>M: start frame (assistant placeholder, capabilities)
    M->>R: transition + event
    R-->>M: snapshot.messages + placeholder bubble
    M->>P: setMessagesSynced / setStatus("streaming")
    S-->>M: delta / tool / payload / reasoning frames
    M->>R: reconcile assistantId, append deltas, upsert parts
    M->>P: synced setters
    P-->>U: messages prop (grouped into turns)
    S-->>M: done frame (final message, presentation)
    M->>R: merge, strip legacy thinking, clear queue/label
    M->>P: status "ready"
    M->>S: GET /api/chat/session (reconcileSession)
    S-->>M: canonical transcript
    M->>P: replace streamed state (never with empty)
```

Reducer rules worth knowing (`chat-stream-state.ts`):

- `start` opens a placeholder assistant bubble and stores `adapterCapabilities`; `delta` appends text; `tool`/`payload`/`reasoning` upsert parts (reasoning renders as a `tool-FleetReasoning` part and is gated on the `reasoning-summary-v1` feature).
- When the server assigns the real message id, `reconcileAssistantId` renames (or creates) the bubble instead of duplicating it.
- `message` frames for the user replace the optimistic copy; assistant messages merge by id, preserving streamed parts when the incoming body is empty.
- `presentation` frames apply only when their `revision` advances; `queue`, `plan`, `state`, `compaction`, and `retry` frames update the queue, plan label, and the activity label (via `labelForState` — "Working", "Thinking", "Executing", …).
- Legacy raw `thinking` frames are ignored; `stripLegacyThinkingParts` removes them at merge time. A `done` frame with `sessionReset` is treated as a reconnection marker, not completion, so the in-flight bubble survives.
- Error frames pass through the reducer untouched — `usePiChatMessaging` throws them to the send path instead, where the optimistic user message is removed and recovery (`use-pi-chat-forbidden-session.ts`) may kick in.

Message part surgery lives in `chat-message-helpers.ts`: `createOptimisticUserMessage`, `settleOptimisticUserMessage`, `removeOptimisticUserMessage`, `appendAssistantDelta`, `upsertAssistantToolPart` (tool parts insert before the text part), `upsertAssistantPayloadPart`, and `createFleetReasoningPart`.

### Sending, steering, and queueing

`sendMessage` first checks the status and the stream-admission set: if a turn is in flight, the message goes through `enqueueDuringStream` — an optimistic user message plus a serialized POST with `streamingBehavior: "steer"` (Enter) or `"followUp"` (Alt+Enter). Submissions chain through `queuedSubmissionTailRef`, and a `createStreamAdmission` promise gates each queued POST on the main stream's `start`/`queue` frames. A fresh send without a session goes through `ensureSession`, whose memoized create-promise prevents two concurrent sends from creating two sessions.

After a terminal `done`, the transport always calls `reconcileSession` (`loadSession` + `refreshSessions`): the canonical transcript wins over the live stream, except that a transiently empty snapshot never replaces a non-empty streamed answer. `session-command` done frames (slash commands sent through the chat transport) settle the optimistic user message locally instead of feeding the reducer.

### The SSE side channel

`usePiChat` opens one `EventSource` per visible session at `/api/chat/events?sessionId=…`, passing the stored `lastEventId` cursor (`sessionStorage` key `pi:sse:last-event-id:<sessionId>`; the browser's own `Last-Event-ID` covers native reconnects). It reconnects manually after 2 s. While a turn is `streaming`/`submitted` the NDJSON stream wins and frames are skipped; otherwise it applies:

- `connected` — records `FleetAdapterCapabilities`.
- `presentation` — revision-gated `PrimeAgentSessionPresentation` snapshots.
- `reasoning` — capability-gated reasoning presentation upserts.
- `tool` with a `tool-Question` part — appends a pending-question assistant message.
- `state` — activity label; `agent_settled` triggers a full transcript resync via `loadSession`.
- `queue` — steering/follow-up queue badges.

### Session lifecycle and recovery

On mount, `usePiChat` restores the stored session (or the newest for the stored project, or the first session) via `listSessions` + `loadSession`, hydrating durable plan presentations with `hydratePlanPresentationMessages`. `startNewSession`, `resumeSession`, `switchProject`, and `deleteSession` reset the same state slices; `stop` aborts the controller, aborts the session server-side (`abortSession`), and clears queue/label. Failures classified as forbidden ("Session belongs to another user") or unknown (404) run `runForbiddenSessionRecovery`, which resets everything and creates a fresh session in the target project.

### Questions and plan decisions

`answerQuestion` posts to `/api/chat/question`; when the server returns a follow-up `message`, it is sent as a new turn. For plan-decision tool calls (ids prefixed `plan-mode-decision`, detected by `isPlanDecisionToolCall` in `plan-state.ts`), `usePiChat`'s `submitQuestionAnswer` resolves the decision locally with helpers from `use-pi-chat-plan-decisions.ts`, persists the resulting `ChatPlanPresentation` via `upsertPlanPresentation`, and for `execute`/`refine` sends the corresponding plan-action turn. `use-pending-question-bar.ts` scans for the last pending `tool-Question` part (`question-pending.ts` decides "pending"), buckets multi-question answers, and submits a single `{ kind: "questions", answers }` payload once every question is answered; skip resolves immediately.

## Session sidebar model

The sidebar's data shape is computed by pure functions in `web/design/src/components/product/fleet-pi/session-sidebar-model.ts`:

- `INITIAL_SESSION_COUNT = 5` — per-project paging threshold.
- `displayProjectSessions` — draft sessions (`messageCount === 0`) are hidden unless active.
- `sortSessions` / `sortProjectsByActivity` — newest first; projects order by their latest session activity, ties broken by registry order.
- `visibleProjectSessions` — show-more paging that always keeps the active session visible.

`useFleetSessionSidebarViewModel` turns `projects` + `sessions` into a `SidebarResource` tree (ids like `project:<id>`, `session:<id>`, `new-session:<id>`, `toggle:<id>`, plus an `Unassigned` group), persists expanded projects to `localStorage`, drives directory browsing (with `directoryToken`) for project creation, and builds the rename/fork/panel/delete menus and search selection. The shell passes data and action callbacks into `FleetSessionSidebar`.

## Conversation turn rendering

Rendering happens in the design package: `FleetPiAgentChat` (`web/design/src/components/product/fleet-pi/chat/fleet-pi-agent-chat.tsx`) groups the flat message list with `groupMessages` into `ConversationTurn`s — one optional `user` message plus the assistant messages that follow it; local-source assistant messages (slash-command echoes) start their own turn. Each turn renders through the memoized `ConversationTurnView`, so completed turns do not rerender while the active turn streams — a contract pinned by `web/app/src/lib/pi/conversation-turn-rendering.test.tsx`.

Derived conversation helpers live in `web/app/src/lib/pi/use-chat-view.ts`: `getActiveSessionLabel` (presentation name → session title → last real user message → id) and `buildContextSuggestions` (suggestions keyed off the last assistant turn's tool parts — e.g. `tool-Write`/`tool-Edit` offer "Review the changes…", `tool-Bash` offers "Explain the output", structured failures offer "Fix the error").

## Integration points

- [the typed HTTP/SSE client](packages--web-app--api-client): transport used by every layer here.
- [streaming chat](features--streaming-chat) and [tool cards](features--tool-cards): the visible behaviors this state drives.
- [session presentation](primitives--session-presentation) and [projects and sessions](features--projects-and-sessions): the durable server state mirrored into `presentation` and the sidebar.
- [design system](packages--web-design): renders the state; turn grouping and sidebar view model live there.
- [patterns](how-to-contribute--patterns-and-conventions): the ref-mirroring and synced-setter conventions used by `usePiChat`.

## Entry points for modification

- New stream frame handling: extend `applyChatStreamEvent` in `web/app/src/lib/pi/chat-stream-state.ts` (keep it pure), and add tests in `chat-stream-state.test.ts`.
- New turn-time behavior (optimistic updates, admission, reconciliation): `web/app/src/lib/pi/use-pi-chat-messaging.ts`.
- New out-of-turn push: the SSE effect in `web/app/src/lib/pi/use-pi-chat.ts` — respect the streaming/submitted guard.
- New composer capability: thread it through `useChatWorkspaceData`'s `composer` group; local slash commands belong in `slash-commands.ts` + `use-local-slash-actions.ts`.
- Sidebar behavior: keep the math in `session-sidebar-model.ts` (pure) and only wire callbacks in the view model.

## Key source files

| File | Purpose |
| --- | --- |
| `web/app/src/lib/pi/use-pi-chat.ts` | Conversation state, SSE side channel, session lifecycle, Q&A |
| `web/app/src/lib/pi/use-pi-chat-messaging.ts` | Turn transport: send, steer, queue, reconcile |
| `web/app/src/lib/pi/chat-stream-state.ts` | Pure stream-event reducer and snapshot type |
| `web/app/src/lib/pi/chat-message-helpers.ts` | Message/part creation and upsert helpers |
| `web/app/src/lib/pi/use-chat-shell-state.ts` | Shell UI state and panel actions |
| `web/app/src/lib/pi/use-chat-workspace-data.ts` | Composition into the shell view model |
| `web/app/src/lib/pi/use-chat-storage.ts` | localStorage persistence of session metadata |
| `web/app/src/lib/pi/use-chat-view.ts` | Session labels and context suggestions |
| `web/app/src/lib/pi/use-pending-question-bar.ts` | Pending `tool-Question` bar with multi-question bucketing |
| `web/app/src/lib/pi/use-pi-chat-forbidden-session.ts` | Forbidden/unknown-session recovery |
| `web/design/src/components/product/fleet-pi/session-sidebar-model.ts` | Pure sidebar sorting/paging rules |
| `web/design/src/components/product/fleet-pi/session-sidebar/view-model.tsx` | Sidebar tree, menus, search, directory browsing |
| `web/design/src/components/product/fleet-pi/chat/fleet-pi-agent-chat.tsx` | Turn grouping and memoized turn rendering |
| `web/app/src/lib/pi/conversation-turn-rendering.test.tsx` | Pins the no-rerender turn contract |
