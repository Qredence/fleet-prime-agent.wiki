# Streaming chat

Active contributors: Zachary BENSALEM

A chat turn is one HTTP POST whose response body is a newline-delimited JSON stream, plus a separate server-sent events channel that carries everything that happens outside a turn and lets reconnecting clients catch up. The browser treats the NDJSON stream as authoritative while a turn is in flight, folds every frame through an idempotent reducer, and falls back to a full transcript refetch when the replay window overflows.

## Purpose

From the user's point of view: send a message, watch the assistant bubble grow token by token with tool cards interleaved, optionally interrupt (`Stop`), and keep the conversation correct through network drops, tab reloads, and session switches. Steering and follow-up messages typed mid-turn are queued server-side and the UI shows them in a queue badge until they run.

## How it works

### The NDJSON turn stream

`POST /api/chat` (`web/server/src/handlers/chat.ts`, `handleChatPost`) validates the body with `ChatRequestSchema`, resolves or resumes the session through `PrimeBridge`, applies an optional model/thinking-level change, and returns `Content-Type: application/x-ndjson`. Every line is a `ChatStreamEvent` frame defined in `web/protocol/src/chat-protocol.ts`:

| Frame | Meaning |
| --- | --- |
| `start` | First frame. Carries the assistant message id, `runId`, `sessionId`, optional `requestKind: "session-command"`, and `adapterCapabilities` (currently `reasoning-summary-v1`). |
| `delta` | Appended assistant text for the current message. |
| `tool` | A tool part upsert (input streaming, output, state change), keyed by `toolCallId`. |
| `reasoning` / `payload` | Controlled reasoning presentation and structured payload parts (both gated on capabilities/identity). |
| `state` | Activity signals (`agent_start`, `turn_start`, `tool_start`, `agent_settled`, ...). |
| `queue` | Current steering and follow-up queue contents. |
| `plan`, `compaction`, `retry` | Plan progress, context compaction phases, provider retry attempts. |
| `done` | Terminal success frame with the full final `ChatMessage` and the session `presentation`. `sessionReset: true` marks a runtime re-attachment, not turn completion. |
| `error` | Terminal failure frame. |

The response stream does not generate frames itself. It subscribes to `bridge.addEventListener(...)` and mirrors every frame dispatched for the session, so what the client sees is exactly what also lands in the SSE ring buffer. Two special behaviors:

- **`chooseChatStartId`** decides the `start` frame's message id. A queued steer/follow-up may continue the active assistant bubble only when the session is actually streaming, the mapper is in a run, and a `currentMessageId` exists; otherwise a fresh `crypto.randomUUID()` is used. This prevents a normal send after an interrupted run from reusing a stale in-flight id and overwriting an older turn's text.
- **`streamingBehavior`** defaults to `"steer"` (`resolveChatStreamingBehavior`). The value is passed to `PrimeBridge.prompt`, which forwards it to `connection.promptAndWait` with `queueIfBusy: true`; the engine either admits the prompt into the running turn (steer) or queues it to run after the turn settles (followUp).
- If the prompt settles but no terminal `done` reached the POST's own listener (e.g. the subscription was dropped during Vite HMR), the handler reconstructs a `done` frame from the canonical transcript via `bridge.getMessages` instead of leaving the browser streaming forever. A prompt rejection writes an `error` frame and closes.

### The SSE channel and ring buffer

`GET /api/chat/events?sessionId=` (`web/server/src/handlers/chat-events.ts`) is a `text/event-stream` response. Every dispatched frame is also pushed into a per-session `RingBuffer` (`web/server/src/ring-buffer.ts`, capacity 500) with a monotonically increasing `seq`; the SSE route writes `id: <seq>` on each event so clients can resume.

- On connect the route always writes a `connected` frame with `adapterCapabilities`. The `start` frame of a turn is never ring-buffered by the POST path, so the SSE channel re-advertises capabilities for reconnecting clients that missed it.
- `Last-Event-ID` (or a `lastEventId` query parameter, since `EventSource` only sends the header on native reconnects of the same instance) is the resume cursor. `replaySince` returns every entry with `seq` greater than the cursor.
- If the cursor is older than the oldest retained entry, `replaySince` reports `overflowed: true` and the route writes a `state` frame with `agent_settled` / `message: "resync-required"`. The client then refetches `GET /api/chat/session` and rebuilds its transcript instead of trusting partial replay.
- First-time connects (`lastEventId === 0`) replay the whole buffer but filter it: answered `tool-Question` events stay in the buffer without a terminal frame, so `shouldReplaySseEvent` (`web/server/src/sse-replay.ts`) only re-emits Question events whose `toolCallId` is still pending in the `PendingDialogRegistry`. Any client replaying mid-cursor gets everything unfiltered.
- A 15-second `: heartbeat` comment keeps the connection alive; aborting the request clears the interval and the bridge listener.

### Browser side

`usePiChat` (`web/app/src/lib/pi/use-pi-chat.ts`) owns one `EventSource` per visible session with manual reconnect (2 s backoff after `onerror`). The SSE cursor is persisted in `sessionStorage` under `pi:sse:last-event-id:<sessionId>`; because a freshly created `EventSource` only sends `Last-Event-ID` on native reconnect, the hook also passes the stored cursor as a query parameter. While `status` is `"streaming"` or `"submitted"`, SSE frames are ignored except for `connected` (capability refresh), `presentation` (revision-gated update), and out-of-turn pushes; the in-flight NDJSON stream is authoritative.

`sendMessage` in `use-pi-chat-messaging.ts` opens the turn:

1. If no session exists yet, `ensureSession` lazily creates one (`POST /api/chat/new`), guarded by an in-flight promise so concurrent sends do not race.
2. An optimistic user message is appended; on error it is removed.
3. `chatClient.streamMessage` POSTs to `/api/chat` and pipes lines through `readChatStream` (`web/app/src/lib/pi/chat-fetch.ts`), which JSON-parses each line, zod-validates structural events (with a fast path for high-frequency `delta` frames), and warns on per-type sequence gaps.
4. Each frame goes through `applyChatStreamEvent`, the reducer in `web/app/src/lib/pi/chat-stream-state.ts`.
5. When the stream settles, `reconcileSession` refetches the canonical transcript and replaces the streamed state with it, but never with an empty snapshot while a live answer is visible.

The reducer is idempotent by identity:

- `start` opens a placeholder assistant bubble with the frame's id; `reconcileAssistantId` renames (or creates) that bubble once the mapper's real `messageId` arrives on `delta`/`tool` frames, so replayed or reordered frames cannot duplicate bubbles.
- `delta` appends text to the tracked assistant id. `tool` and `payload` parts upsert by `toolCallId`; `reasoning` presentations upsert by message id, but only when `adapterCapabilities` advertises `reasoning-summary-v1`.
- `done` replaces the in-flight bubble with the final message (carrying forward already-streamed reasoning/payload parts when the final body is empty), clears the queue, applies the terminal `presentation` if its revision is newer, and resets the tracked assistant id. `done` with `sessionReset: true` is dropped: it signals runtime re-attachment, not completion.
- `thinking` frames from older adapters are ignored so raw provider reasoning never reaches the transcript.
- `state`, `compaction`, and `retry` frames drive the composer's activity label (Working/Waiting/Thinking/Writing via `labelForState`).

### Session reload

Loading a session is history fetch plus SSE replay. `client.loadSession` (`GET /api/chat/session`) returns the canonical messages, plan presentations, and presentation; the hook hydrates them, then the session-scoped `EventSource` connects with the stored cursor and replays anything dispatched since. With no stored cursor, replay only re-surfaces still-pending dialogs, which is how a reloaded tab rediscovers an unanswered question.

```mermaid
sequenceDiagram
    participant B as Browser (use-pi-chat)
    participant S as Server (chat-events.ts)
    participant R as RingBuffer(500)
    participant P as PrimeBridge
    participant E as Engine session

    B->>S: GET /api/chat/events?sessionId&lastEventId=42
    S-->>B: connected (adapterCapabilities)
    S->>R: replaySince(42)
    alt cursor within window
        R-->>S: entries seq > 42
        S-->>B: id: 43..N frames
    else overflow (oldest seq > 43)
        R-->>S: overflowed: true
        S-->>B: state agent_settled / resync-required
        B->>S: GET /api/chat/session
        S->>P: getMessages + presentation
        S-->>B: canonical transcript (full resync)
    end
    Note over B: sessionStorage cursor pi:sse:last-event-id:<sid><br/>updated from each event id
    E->>P: AgentConnectionEvent
    P->>P: mapAgentConnectionEvent -> ChatStreamEvent[]
    P->>R: push(seq) + notify listeners
    R-->>S: flush on listener tick
    S-->>B: id: seq, event: message, data: frame
```

### Abort

`POST /api/chat/abort` (`web/server/src/handlers/chat-abort.ts`) requires `sessionId` and calls `PrimeBridge.abort`, which cancels every pending dialog in the session (`PendingDialogRegistry.cancelAll` with reason `user-abort`) and then `connection.abort()`. On the client, `stop()` aborts the fetch controller of the in-flight POST stream, calls `abortSession`, drops the stream's admission so queued submissions reject, resets `status` to `"ready"`, and clears the queue badge.

### Queued steering and follow-ups

Sending while a turn is active routes to `enqueueDuringStream` instead of a fresh turn. Enter sends a `steer`, Alt/Option+Enter sends a `followUp`; both POST to `/api/chat` with `streamingBehavior` set. The engine queues the prompt (`queueIfBusy: true`); the mapper turns `session_action_update` events into `queue` frames (`{ type: "queue", steering, followUp }`) which reach the enqueueing client on its own POST stream. When a `queue` frame arrives the client resolves that submission's admission promise, updates the queue badge, and refreshes the session list (the `queue` frame itself only lands on the main turn's stream). Submissions serialize through a chained tail promise so each waits for the previous stream's admission before POSTing.

## Key source files

| File | Role |
| --- | --- |
| `web/server/src/handlers/chat.ts` | `POST /api/chat` turn handler, `chooseChatStartId`, `streamingBehavior` defaulting, session-command POST completion, transcript-fallback `done`. |
| `web/server/src/handlers/chat-events.ts` | `GET /api/chat/events` SSE route: `connected` frame, `Last-Event-ID`/query cursor, replay flush, overflow signaling, heartbeat. |
| `web/server/src/handlers/chat-abort.ts` | `POST /api/chat/abort`. |
| `web/server/src/ring-buffer.ts` | 500-frame ring buffer with `seq` numbering and overflow detection. |
| `web/server/src/sse-replay.ts` | Replay filtering for first-time clients and entry normalization across HMR. |
| `web/server/src/pending-dialogs.ts` | Dialog registry consulted by SSE replay; answers via `POST /api/chat/question`. |
| `web/server/src/prime-bridge.ts` | `#dispatch` to ring buffer + listeners, `replaySince`, `prompt`/`steer`/`followUp`/`abort`. |
| `web/app/src/lib/pi/use-pi-chat.ts` | Per-session `EventSource`, sessionStorage cursor, resync on `agent_settled`, stop/new/resume. |
| `web/app/src/lib/pi/use-pi-chat-messaging.ts` | Turn submission, optimistic messages, queue admission, transcript reconciliation. |
| `web/app/src/lib/pi/chat-stream-state.ts` | Idempotent `applyChatStreamEvent` reducer. |
| `web/app/src/lib/pi/chat-fetch.ts` | `readChatStream` NDJSON parsing, validation fast path, sequence-gap warnings. |
| `web/app/src/lib/pi/chat-client.ts` | Typed fetch wrappers (`streamMessage`, `abortSession`, `loadSession`). |

## Edge cases and known gaps

- Ring buffer capacity is per session and in-memory (500 frames); a server restart empties it, so any `lastEventId` cursor stored in `sessionStorage` points at a dead window and the reconnecting client effectively gets a first-time replay.
- Pending dialogs are not persisted: a server restart cancels the engine-side awaits, and the 60 s dialog timeout auto-cancels with a `tool-Question` `output-error` frame so UIs clear the card. See [Tool cards](features--tool-cards).
- The `start` frame is never ring-buffered; capabilities are re-advertised by the SSE `connected` frame instead, and the POST stream supplies `start` for its own turn only.
- `done` frames with `sessionReset: true` are deliberately dropped by both the reducer and the POST handler so runtime re-attachment does not end a live turn prematurely.
- Queue frame delivery is asymmetric: `queue` events ride the main turn's NDJSON stream, so a steering submission refreshes the session list to update the badge instead of waiting for an event it will never receive.
- `readChatStream` skips zod validation for `delta` frames for performance; malformed deltas are passed through and surface as reducer no-ops rather than errors.

## Related pages

- [Slash commands](features--slash-commands) — backend session commands share this POST stream but complete with a synthetic `done` frame.
- [Tool cards](features--tool-cards) — rendering `tool` frames and answering `tool-Question` dialogs.
- [Session presentation](features--session-presentation) — the `presentation` payload carried in `done` frames and pushed over SSE.
- [Web API](api--web-api) — full endpoint reference.
- [Architecture](overview--architecture) — transport boundaries and layer map.
