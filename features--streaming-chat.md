# Streaming chat

**Active contributors:** Zachary BENSALEM

## User story

You type a message and it appears in the transcript immediately, before the server has even acknowledged it. As the agent works, its reply streams in token by token, tool cards pop open and fill with output, and a status label under the composer tracks what the agent is doing ("Thinking", "Executing", "Compacting session"). If you hit Enter mid-turn your message steers the running turn; Alt+Enter queues it as a follow-up. If your laptop sleeps and the page reconnects, the transcript comes back exactly where it left off.

## How it works

A turn crosses five layers: the composer hook, the chat POST route, the bridge, the event mapper, and back down through the client reducer into the design-system renderers.

**Client send.** `sendMessage` in `web/app/src/lib/pi/use-pi-chat-messaging.ts` first appends an optimistic user message (`createOptimisticUserMessage`, flagged `optimistic: true`), lazily creates a session through `ensureSession` if none exists, then calls `client.streamMessage`. When a turn is already running, Enter routes to `enqueueDuringStream` with `streamingBehavior: "steer"` and Alt+Enter with `"followUp"`; queued submissions are serialized through stream-admission promises so a queued send waits for the active stream to admit it before POSTing.

**POST `/api/chat`.** The TanStack Start file route `web/app/src/routes/api/chat.ts` mounts `handleChatPost` from `web/server/src/handlers/chat.ts`. The handler validates the body with `ChatRequestSchema`, resolves or resumes the session through the bridge, splits managed attachments into inline images and text context, and opens a `ReadableStream` answered as NDJSON (`Content-Type: application/x-ndjson; charset=utf-8`). It writes a `start` frame first — `chooseChatStartId` gives a queued steer/follow-up the live assistant bubble id, everything else a fresh one — then fires `bridge.prompt`, which calls `session.connection.promptAndWait(text, { images, streamingBehavior, queueIfBusy: true })`. Until the promise settles the handler forwards mapped frames to the response, attaching the latest presentation to terminal `done` frames, and closes on `done`/`error`. If the listener was lost (HMR, reconnect) but `promptAndWait` settled, it synthesizes a `done` from the canonical transcript via `bridge.getMessages` so the browser never hangs in a streaming state.

**Engine events to frames.** Each bridge session owns an [event mapper](packages--web-server--event-mapper) state (`web/server/src/event-mapper.ts`). The bridge's `connection.subscribe` callback runs `mapAgentConnectionEvent`, turning engine events into `ChatStreamEvent` frames — `delta` from `text_delta`, `tool` frames from `tool_execution_start/update/end`, `state`, `queue`, `compaction`, `retry`, `presentation` — and `#dispatch` fans each frame out to (a) the per-session ring buffer and (b) all live listeners, which is how the POST stream and the SSE side channel see the same events.

**SSE side channel.** `GET /api/chat/events` (`web/server/src/handlers/chat-events.ts`) is the out-of-band channel: it first writes a `connected` frame carrying `FLEET_ADAPTER_CAPABILITIES` (the POST `start` frame is never ring-buffered, so reconnecting clients would otherwise lose the reasoning gate), replays buffered frames after the client's `Last-Event-ID` cursor, then streams live. First-time clients (cursor 0) only get `tool-Question` frames that are still pending. A 15-second heartbeat comment keeps proxies from closing the connection.

**Client reduction.** `readChatStream` in `web/app/src/lib/pi/chat-fetch.ts` parses NDJSON lines, fast-pathing high-frequency deltas and Zod-validating only structural event types, with sequence-gap warnings per session. `applyChatStreamEvent` in `web/app/src/lib/pi/chat-stream-state.ts` folds each event into a `ChatStreamSnapshot` (messages, presentation, queue, activity label, session metadata): `start` creates the assistant bubble and resolves admission; `delta` appends text; `tool`/`payload`/`reasoning` upsert parts; `message` (user) replaces the optimistic bubble; `done` merges the terminal message, carries forward reasoning parts, clears the queue, and drops the in-flight id. The optimistic user message is settled by the echoed server `message` event, or removed on failure/abort. After the POST resolves, `reconcileSession` refetches the canonical transcript and session list — the live stream can hold transient tool updates the final message lacks — but never replaces a non-empty live answer with an empty snapshot.

**Reconnection and replay.** Each visible session keeps one `EventSource` (opened by `use-pi-chat.ts`), persisting its cursor under `pi:sse:last-event-id:<sessionId>` in `sessionStorage`. On manual reconnect the cursor is also passed as a `lastEventId` query param, because `EventSource` only sends the header on its own native reconnect. Server-side, `web/server/src/ring-buffer.ts` stores the last 500 frames per session with monotonic `seq`; `replaySince` returns everything after the cursor, and if the cursor is older than the oldest retained entry it flags `overflowed`, and the SSE handler emits a `state: agent_settled` resync frame — the client then refetches the transcript via `loadSession` instead of trusting a partial replay.

```mermaid
sequenceDiagram
    participant U as Composer
    participant C as use-pi-chat-messaging
    participant R as POST /api/chat
    participant B as PrimeBridge
    participant M as event mapper
    participant D as Prime Agent daemon
    participant SSE as GET /api/chat/events

    U->>C: submit message
    C->>C: optimistic user message
    C->>R: POST (NDJSON stream)
    R->>B: promptAndWait(text)
    B->>D: prompt (queueIfBusy)
    D-->>M: agent events
    M-->>B: ChatStreamEvent frames
    B-->>R: live frames (listener)
    B-->>SSE: ring buffer + live frames
    R-->>C: start / delta / tool / done
    C->>C: applyChatStreamEvent
    C->>R: loadSession reconcile after done
    SSE-->>C: out-of-turn pushes (presentation, question, queue)
    Note over SSE,C: reconnect replays ring buffer after Last-Event-ID
```

## Key modules

| Module | What it does |
| --- | --- |
| `web/app/src/lib/pi/use-pi-chat.ts` | Session-level chat state: session load/resume/create, per-session SSE `EventSource` with cursor persistence, presentation updates, question answering. |
| `web/app/src/lib/pi/use-pi-chat-messaging.ts` | Turn lifecycle: optimistic sends, stream admission, steer/follow-up enqueueing, stream event handling, post-turn reconciliation. |
| `web/app/src/lib/pi/chat-stream-state.ts` | `applyChatStreamEvent` — the pure reducer folding frames into the snapshot (assistant bubble reconciliation, presentation revision gating, done merge). |
| `web/app/src/lib/pi/chat-fetch.ts` | `readChatStream` NDJSON reader with schema fast-path, `ChatRequestError` envelopes, and `labelForState` loader labels. |
| `web/app/src/lib/pi/chat-message-helpers.ts` | Message/part mutations: optimistic create/settle/remove, delta append, tool/payload/reasoning part upserts. |
| `web/app/src/lib/pi/chat-runtime-url.ts` | Resolves `/api/chat*` against `VITE_FLEET_PI_CHAT_RUNTIME_URL` when the client is served away from the runtime. |
| `web/app/src/routes/api/chat.ts`, `web/app/src/routes/api/chat/events.ts` | TanStack Start file routes mounting the server handlers. |
| `web/server/src/handlers/chat.ts` | `handleChatPost` — request validation, attachment mapping, `start` frame, NDJSON stream, session-command completion frames. |
| `web/server/src/handlers/chat-events.ts` | `handleChatEventsGet` — SSE channel: `connected` capabilities frame, ring-buffer replay with pending-question filtering, overflow resync, heartbeat. |
| `web/server/src/event-mapper.ts` | Engine events to `ChatStreamEvent` frames; per-run message ids, tool lifecycle, presentation emission. |
| `web/server/src/prime-bridge.ts` | Session registry, `promptAndWait` dispatch, frame fan-out (`#dispatch`), ring buffer ownership. |
| `web/server/src/ring-buffer.ts` | Per-session bounded replay buffer (capacity 500) with overflow detection. |
| `web/server/src/sse-replay.ts` | Replay filters: only still-pending `tool-Question` frames for cursor-0 clients; unwraps pre-fix ring entries. |
| `web/protocol/src/chat-protocol.ts` | The `ChatStreamEvent` union and `FLEET_ADAPTER_CAPABILITIES` shared by every layer. |

## Configuration and extension points

- `VITE_FLEET_PI_CHAT_RUNTIME_URL` — base URL for the runtime API when the client build is served separately; only the four prefixes in `RUNTIME_API_PREFIXES` (`/api/health`, `/api/chat`, `/api/projects`, `/api/workspace`) are redirected.
- `PRIME_BRIDGE_DEBUG=1` — stderr tracing of prompt admission, session resolution, and raw connection events through the POST handler and bridge.
- Ring-buffer capacity — `PrimeBridge` options `ringBufferCapacity` (default 500); dialog timeout via `dialogTimeoutMs` (default 60 s).
- New event kinds — extend the `ChatStreamEvent` union in `web/protocol/src/chat-protocol.ts` and the Zod schema, then handle them in `mapAgentConnectionEvent` (server) and `applyChatStreamEvent` (client). Low-frequency structural events must be added to the Zod-validation list in `readChatStream`; delta-like events can take the fast path.
- Loader labels — `labelForState` in `chat-fetch.ts` maps state names to the composer's activity label; extend it when the engine grows new lifecycle states.
- Adapter capabilities — bump `FLEET_ADAPTER_CAPABILITIES` features (e.g. `reasoning-summary-v1` gates reasoning panels on both channels) when a feature needs client-side opt-in.

## Integration with the rest of the system

Frames are defined once in `web/protocol` and documented as the [chat stream event](primitives--chat-stream-event) primitive; tool frames inside the stream render through the [tool cards](features--tool-cards) pipeline. The SSE channel also carries [session presentation](features--session-presentation) updates and extension question dialogs. The full HTTP surface, including the command and plan-presentation endpoints this feature calls, is in [web API](api--web-api); the bridge side is detailed in [prime bridge](packages--web-server--prime-bridge) and [http handlers](packages--web-server--http-handlers), and the client state model in [chat state](packages--web-app--chat-state).
