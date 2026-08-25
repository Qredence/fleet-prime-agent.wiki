# Web app

Active contributors: Zachary BENSALEM

## Purpose

`web/app` is the TanStack Start host for Fleet Prime's browser UI. It owns the route tree, an SSR document shell, and thin `/api/*` route wrappers that delegate every request to `@prime-agent/web-server` handlers. It also hosts the client-side chat runtime: React Query wiring for REST data plus the `web/app/src/lib/pi/` hook family that runs NDJSON turn streams, consumes SSE pushes, and drives plan cards, attachments, slash commands, and panel keybindings. All real logic lives in `web/server` (see [packages/web-server](packages--web-server)); this package is deliberately the thinnest layer that can hold React state.

Browser code imports only `@prime-agent/web-protocol` types/schemas and `@prime-agent/web-design` components — never engine `@earendil-works/*` packages (those stay SSR-external in `web/app/vite.config.ts` and are touched only inside `web/server`).

## Directory layout

```
web/app/
├── ARCHITECTURE.md              # process boundary + wire surface reference
├── playwright.config.ts         # e2e config (tests under web/app/playwright/)
├── vite.config.ts               # tanstackStart() + tailwindcss plugins, port 3000, host 127.0.0.1
├── vitest.config.ts             # unit tests colocated in src/lib/pi/*.test.*
└── src/
    ├── router.tsx               # TanStack Router instance
    ├── routeTree.gen.ts         # generated route tree (do not edit)
    ├── routes/
    │   ├── __root.tsx           # html shell, QueryClientProvider, MotionRuntime, Toaster
    │   ├── index.tsx            # the one page: ChatWorkspaceShell composition
    │   └── api/                 # ~25 delegating wrappers (see below)
    └── lib/
        ├── query-client.ts      # singleton QueryClient factory
        ├── auth-stub.ts         # v1 local auth stubs (no bearer tokens)
        ├── analytics-stub.ts    # capture* no-op analytics facade
        ├── workspace-file.ts    # loadWorkspaceFile() helper
        └── pi/                  # client chat runtime (the hook family)
            ├── use-chat-workspace-data.ts   # top-level composition hook
            ├── use-pi-chat.ts               # session lifecycle + SSE subscription
            ├── use-pi-chat-messaging.ts     # turn send / steer / follow-up queueing
            ├── chat-stream-state.ts         # pure event reducer
            ├── chat-client.ts / chat-fetch.ts # typed fetch client + NDJSON reader
            ├── plan-parser.ts / plan-state.ts / plan-presentation.ts
            └── ... (see Key source files)
```

### What the `routes/api/*` wrappers do

Every file under `web/app/src/routes/api/` is a TanStack Start `createFileRoute(...)` with a `server.handlers` block whose body is a single call into `@prime-agent/web-server`, e.g. `web/app/src/routes/api/chat/events.ts` maps `GET` to `handleChatEventsGet(request)` and `web/app/src/routes/api/chat.ts` maps `POST` to `handleChatPost(request)`. No parsing, validation, or bridging happens here — handlers are process-agnostic `Request -> Response` functions, so the wrappers exist only so the router serves them under the same origin. Covered endpoints include `POST /api/chat` (NDJSON turn stream), `GET /api/chat/events` (SSE), `abort`, `question`, `new`, `resume`, `session`, `sessions`, `model(s)`, `providers(+oauth)`, `resources`, `commands`, `settings`, `projects(+browse,fork)`, `workspace/(tree,file,browse,root)`, and `GET /api/health`.

## Key abstractions

| Abstraction | Location | Role |
| --- | --- | --- |
| `getQueryClient()` | `web/app/src/lib/query-client.ts` | Per-process QueryClient (fresh per SSR request, singleton in browser); `staleTime` 60s, `retry` 1, no refetch on focus |
| `chatQueryKeys` + `useChat*` hooks | `web/app/src/lib/pi/chat-queries.ts` | React Query bindings for models, projects, resources, commands, settings, providers, workspace tree; mutations invalidate dependent keys |
| `ChatClient` | `web/app/src/lib/pi/chat-client.ts` | Typed HTTP client; every response parsed through `@prime-agent/web-protocol/chat-protocol.zod`; `streamMessage()` reads NDJSON |
| `readChatStream()` | `web/app/src/lib/pi/chat-fetch.ts` | Incremental NDJSON reader; Zod-validates low-frequency structural frames, fast-paths deltas, warns on sequence gaps |
| `applyChatStreamEvent()` | `web/app/src/lib/pi/chat-stream-state.ts` | Pure reducer `(transition, ChatStreamEvent) -> transition` producing messages/presentation/queue/activity label |
| `usePiChat()` | `web/app/src/lib/pi/use-pi-chat.ts` | Session load/create/resume/delete, question answering, per-session EventSource with persisted `Last-Event-ID` |
| `usePiChatMessaging()` | `web/app/src/lib/pi/use-pi-chat-messaging.ts` | Turn submission, lazy `ensureSession()`, stream admission promises, steer vs follow-up enqueue during a live turn |
| `PlanModeState` machine | `web/app/src/lib/pi/plan-state.ts` | Plan mode on/off/executing/pending-decision transitions and `tool-PlanWrite` part synthesis |
| `hydratePlanPresentationMessages()` | `web/app/src/lib/pi/plan-presentation.ts` | Rebuilds plan cards onto assistant messages after reload/resume using persisted `ChatPlanPresentation`s |
| `usePanelKeybindings()` | `web/app/src/lib/pi/panel-keybindings.ts` | Global keyboard shortcuts backed by localStorage-overridable defaults |
| `resolveChatApiUrl()` | `web/app/src/lib/pi/chat-runtime-url.ts` | Rewrites `/api/*` URLs to `VITE_FLEET_PI_CHAT_RUNTIME_URL` when a remote runtime is configured |

## How it works

### Routing and shell

TanStack Start file-based routing generates `web/app/src/routeTree.gen.ts`. `web/app/src/routes/__root.tsx` renders the `<html>` document (`shellComponent`), injects `@prime-agent/web-design/globals.css`, and wraps the tree in `MotionRuntime` (motion feature loader), `QueryClientProvider`, and a Sonner `Toaster`. There is exactly one real page: `web/app/src/routes/index.tsx`. Its `ChatWorkspaceShell` calls `useChatWorkspaceData()` (the mega-composition hook), wires `usePanelKeybindings()`, and lays out `ChatCommandPalette`, `RightPanelProvider`, `ChatApp` + `FleetSessionSidebar` (animated sidebar inset), `ChatWorkspaceLayout` with `RightPanelShell` as the side panel, and the `ChatPanel` (which renders the design-system `FleetPiAgentChat`). Settings, fork picker, and command palette dialogs hang off the same state.

### Client data flow

REST data flows through React Query: `useChatWorkspaceData()` pulls providers, projects, models, resources, commands, and settings via `web/app/src/lib/pi/chat-queries.ts`; mutations write through `setQueryData` and invalidate dependents (e.g. updating settings invalidates models/resources/commands). The active session id + project id persist in `localStorage` under `fleet-prime:v1:chat-session` (`web/app/src/lib/pi/use-chat-storage.ts`) and hydrate `initialSessionMetadata`, which `usePiChat` replays through `client.loadSession()` on first mount (403 "belongs to another user" triggers forbidden-session recovery instead of an error toast). Conversation state itself does **not** go through React Query — it lives in refs mirrored into `useState` inside `usePiChat` so the reducer always sees current values without stale closures.

### Sending a turn

`sendMessage()` in `web/app/src/lib/pi/use-pi-chat-messaging.ts`: creates an optimistic user bubble, lazily materializes a prime-agent session via memoized `ensureSession()` if none exists, then POSTs the `ChatRequest` and pumps frames through the pure reducer in `chat-stream-state.ts`. If a turn is already running for the visible session, Enter steers (`streamingBehavior: "steer"`) and Alt+Enter queues a follow-up; queued submissions serialize through an admission promise resolved by the main stream's `start`/`queue` frames. Session-command echoes (`requestKind: "session-command"`) settle the local bubble without feeding the main turn reducer. Errors roll back the optimistic bubble; aborts remove it.

### SSE consumption and reconnect

`usePiChat` opens one `EventSource` per visible session against `GET /api/chat/events?sessionId=…&lastEventId=…`. Each message's numeric `lastEventId` is written to `window.sessionStorage` under `pi:sse:last-event-id:<sessionId>` and passed back as a query param on manual reconnects (a fresh `EventSource` would not resend the native header). On error the handler closes the source and retries after 2 seconds. While `status` is `submitted`/`streaming` the NDJSON turn stream is authoritative and most SSE frames are ignored; out-of-turn pushes still land: `presentation` frames (applied only when their revision increases), `connected` adapter-capability frames, gated `reasoning-summary-v1` summaries, late `tool-Question` parts appended as new assistant messages, `queue` updates, and `state` frames — including `agent_settled`, which triggers a silent `loadSession()` resync.

### Plan presentation state machines

Three cooperating modules form the plan pipeline:

1. `web/app/src/lib/pi/plan-parser.ts` extracts ordered todo items from assistant text (numbered lists under a `Plan:` header, then titled-step and plain-line heuristics with minimum counts) and marks `[DONE:n]` progress markers.
2. `web/app/src/lib/pi/plan-state.ts` holds the machine: `plan` mode enables it; extracted todos set `pendingDecision`; choosing execute sets `executing` while unfinished todos remain; refine loops back to enabled. Pending decisions synthesize a `tool-PlanWrite` part with toolCallId `plan-mode-decision-<assistantMessageId>`.
3. On decision, `use-pi-chat-plan-decisions.ts` patches the stored part (`approved`, `executing`, cleared `pendingDecision`), `submitQuestionAnswer()` persists the settled `ChatPlanPresentation` via `PUT /api/chat/session`, and sends the follow-up turn (`Execute the approved plan.` in agent mode, or the refinement text in plan mode). After execution settles, the persisted `executing` flag is cleared so reloads do not show a stale in-flight card.

On resume/reload, `hydratePlanPresentationMessages()` grafts persisted presentations back onto assistant messages before render, and `enhancePlanDecisionMessages()` injects `onExecute`/`onStay`/`onRefine` callbacks into pending parts.

### Workspace browsing UI

The right-panel system (`RightPanelState = resources | workspace | artifacts | null`) is fed by `useChatProjects()` and `useWorkspaceTree(projectId)` queries. Project switching (`selectProject`) picks each project's latest session, clears staged attachments when the session/project changes (`web/app/src/lib/pi/pending-attachment-lifecycle.ts`), and resets the selected workspace path. File previews load through `web/app/src/lib/workspace-file.ts` (`GET /api/workspace/file`). Directory pickers for project registration use `browseProjectDirectories()` with pagination tokens. Kernel liveness polls `GET /api/health` every 15s via `web/app/src/lib/pi/use-kernel-health.ts`. Attachment uploads POST multipart to `/api/chat/session` and stage `UploadedAttachment`s until the next send.

### Keybindings

`web/app/src/lib/pi/panel-keybindings.ts` defines `DEFAULT_FLEET_PANEL_KEYBINDINGS`: Cmd/Ctrl+Shift+1/2/3 toggle Resources/Workspace/Artifacts, Escape closes a panel and refocuses the composer, Cmd/Ctrl+Shift+P focuses the panel, Cmd/Ctrl+Shift+C focuses the chat composer. Overrides load from `localStorage` key `fleet-prime:v1:panel-keybindings` (per-action partial merges); matches require exact modifier parity and are consumed with preventDefault/stopPropagation. Focus targets use `data-fleet-chat-focus` / `data-fleet-panel-focus` markers rendered by the design layer.

## Integration points

- `@prime-agent/web-server`: every `/api` wrapper delegates here; handler internals and PrimeBridge live in [packages/web-server](packages--web-server).
- `@prime-agent/web-protocol`: all request/response/stream shapes are imported and Zod-validated from `chat-protocol.zod`; see [packages/web-protocol](packages--web-protocol).
- `@prime-agent/web-design`: all rendering components; composition details in [packages/web-design](packages--web-design).
- Engine (`packages/coding-agent`): reached only through the server bridge; end-to-end wire behavior in [features/streaming-chat](features--streaming-chat).
- Storage keys: `localStorage` `fleet-prime:v1:chat-session`, `fleet-prime:v1:panel-keybindings`, theme/canvas-width keys owned by `@prime-agent/web-design/lib/canvas-utils`; `sessionStorage` `pi:sse:last-event-id:<sessionId>`.
- Environment: `VITE_FLEET_PI_CHAT_RUNTIME_URL` optionally retargets `/api/health|chat|projects|workspace` prefixes at a remote runtime.

## Entry points for modification

- New endpoint: add the handler in `web/server`, then a one-wrapper file under `web/app/src/routes/api/…` and a method on `ChatClient` in `web/app/src/lib/pi/chat-client.ts`.
- New stream behavior: extend the pure reducer in `web/app/src/lib/pi/chat-stream-state.ts` (and its tests) first; wire UI effects in `use-pi-chat.ts`/`use-pi-chat-messaging.ts` only where a side effect (persistence, navigation, notify) is unavoidable.
- New panel or shortcut: register content in `@prime-agent/web-design`'s `RIGHT_PANEL_REGISTRY`, add a `FleetPanelKeybindingAction` + default binding in `web/app/src/lib/pi/panel-keybindings.ts` (never hardcode key checks).
- New slash command: builtin/local commands in `web/app/src/lib/pi/slash-commands.ts` + actions in `use-local-slash-actions.ts`; session commands ride the normal chat transport untouched.
- New query: follow `chatQueryKeys` conventions in `web/app/src/lib/pi/chat-queries.ts` so invalidation stays coherent.

## Key source files

| Path | Responsibility |
| --- | --- |
| `web/app/src/routes/__root.tsx` | Document shell, global providers, stylesheet injection |
| `web/app/src/routes/index.tsx` | Single-page chat workspace composition |
| `web/app/src/routes/api/chat.ts` (+ siblings) | Delegating server-route wrappers |
| `web/app/src/lib/query-client.ts` | QueryClient defaults and singleton factory |
| `web/app/src/lib/pi/chat-client.ts` | Typed, schema-validated API surface used by every hook |
| `web/app/src/lib/pi/chat-fetch.ts` | NDJSON reader, `ChatRequestError`, activity labels, queue state type |
| `web/app/src/lib/pi/chat-runtime-url.ts` | Remote runtime base-URL resolution |
| `web/app/src/lib/pi/use-pi-chat.ts` | Session lifecycle, questions, SSE subscription with persisted cursor |
| `web/app/src/lib/pi/use-pi-chat-messaging.ts` | Turn send, steering/follow-up admission, capability tracking |
| `web/app/src/lib/pi/chat-stream-state.ts` | Pure `ChatStreamEvent` reducer |
| `web/app/src/lib/pi/plan-parser.ts` / `plan-state.ts` / `plan-presentation.ts` | Plan extraction, machine, persistence hydration |
| `web/app/src/lib/pi/use-chat-workspace-data.ts` | Top-level hook composing queries, sessions, panels, suggestions |
| `web/app/src/lib/pi/chat-queries.ts` | React Query keys and CRUD mutations |
| `web/app/src/lib/pi/panel-keybindings.ts` | Configurable panel shortcuts |
| `web/app/src/lib/pi/use-kernel-health.ts` | Health polling for kernel readiness |
| `web/app/src/lib/pi/question-pending.ts` | Detects unanswered `tool-Question` parts (drives composer question bar) |

### Chat turn, browser side

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant Shell as web/app/src/routes/index.tsx
    participant Hook as usePiChatMessaging
    participant Reducer as applyChatStreamEvent
    participant API as POST /api/chat (NDJSON)
    participant SSE as GET /api/chat/events (SSE)

    U->>Shell: submit prompt (Enter / Alt+Enter)
    Shell->>Hook: sendMessage(text, altKey)
    Hook->>Hook: optimistic user bubble, ensureSession()
    alt turn already streaming
        Hook->>Hook: enqueue steer or follow-up, return
    end
    Hook->>API: POST ChatRequest (JSON)
    API-->>Hook: start frame (assistant placeholder, capabilities)
    Hook->>Reducer: reduce(start)
    Hook-->>Shell: status "streaming", activity label
    loop each streamed frame
        API-->>Hook: delta / tool / reasoning / state / queue frames
        Hook->>Reducer: reduce(event) -> messages, presentation, labels
    end
    par out-of-turn pushes during the turn
        SSE--)Hook: presentation / question / queue frames
        Note over Hook: ignored while streaming except revision-guarded presentations
    end
    API-->>Hook: done frame (final message)
    Hook->>Reducer: reduce(done) -> merge transcript, clear queue
    Hook-->>Shell: status "ready", refreshSessions()
```
