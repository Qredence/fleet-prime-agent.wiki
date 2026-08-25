# Streaming chat

Active contributors: Zachary BENSALEM

A chat turn crosses four processes/layers: the browser composer, the TanStack
Start route layer (`web/app/src/routes/api`), the adapter handlers and bridge
(`web/server/src`), and the vendored engine session
(`packages/coding-agent`). Frames travel on two channels with different jobs:
NDJSON on the turn request, SSE for everything a tab must hear about outside
its own request. Frame shapes are defined once in
`web/protocol/src/chat-protocol.ts` (see
[ChatStreamEvent](primitives--chat-stream-event)).

## End-to-end turn flow

```mermaid
sequenceDiagram
    participant U as User (composer)
    participant C as web/app (use-pi-chat)
    participant H as web/server handlers
    participant B as PrimeBridge
    participant S as AgentSession (engine)
    participant RB as RingBuffer (500/session)

    U->>C: submit text
    C->>H: POST /api/chat/new (lazily, if no sessionId)
    C->>H: POST /api/chat {message, model, attachments, streamingBehavior}
    H->>B: prompt(sessionId, ...) after writing start frame
    B->>S: session.prompt(..., queueIfBusy, resumeIfIdle)
    S-->>B: AgentSessionEvent(s)
    B->>RB: push(frame) + notify listeners
    H-->>C: NDJSON frames (close on done/error)
    C-->>U: reducer folds frames into transcript
    Note over C,H: GET /api/chat/events (SSE) runs in parallel for out-of-turn pushes
```

1. **Submit** — `web/app/src/lib/pi/use-pi-chat-messaging.ts`
   (`sendMessage`) inserts an optimistic user message, ensures a session
   exists (`POST /api/chat/new` via `web/server/src/handlers/chat-new.ts`),
   and calls `client.streamMessage`.
2. **Turn stream** — `web/app/src/routes/api/chat.ts` delegates to
   `handleChatPost` (`web/server/src/handlers/chat.ts`). It validates
   `ChatRequestSchema`, resolves the session (live lookup, else cold resume),
   validates attachments, applies the requested model/thinking level, writes
   a `start` frame carrying `FLEET_ADAPTER_CAPABILITIES`, then fires
   `PrimeBridge.prompt` and forwards matching frames as NDJSON
   (`application/x-ndjson`) until `done` or `error`.
3. **Engine prompt** — `prime-bridge.ts` `prompt()` calls
   `AgentSession.prompt(text, { images, streamingBehavior, queueIfBusy,
   resumeIfBusy: true })`. Backend session commands (`/compact`, `/refine`,
   `/goal`, `/autonomous`; parsed by `web/server/src/session-commands.ts`)
   additionally await `waitForSessionInputIdle()` so the POST can emit a
   synthetic `done` describing the outcome.
4. **Mapping** — every `AgentSessionEvent` flows through
   `web/server/src/event-mapper.ts` (`mapAgentSessionEvent`) into zero or more
   `ChatStreamEvent`s: `delta` for text, `tool` parts with PascalCase types,
   sanitized `reasoning` progress, `queue`, `compaction`, `retry`,
   revision-gated `presentation` frames.
5. **Dispatch** — `PrimeBridge.#dispatch` pushes each frame into the
   session's ring buffer and notifies all listeners (every open turn stream
   and every SSE connection for that session).
6. **Render** — `web/app/src/lib/pi/chat-fetch.ts` (`readChatStream`) splits
   NDJSON lines, Zod-validates structural events (fast-pathing high-frequency
   `delta`), and hands frames to `applyChatStreamEvent`
   (`web/app/src/lib/pi/chat-stream-state.ts`), which reconciles the
   placeholder bubble id with the mapper's `${runId}-aN` id, appends deltas,
   upserts tool parts, tracks activity labels, and merges the terminal
   message on `done`.

## NDJSON vs SSE division of labor

| Channel | Endpoint | Carries | Lifetime |
| --- | --- | --- | --- |
| Turn stream (NDJSON) | `POST /api/chat` | The requesting client's own turn: `start`, deltas, tools, `done`/`error` | Opened per send; closed at terminal frame |
| Live channel (SSE) | `GET /api/chat/events?sessionId=` | Everything dispatched for the session, including out-of-turn pushes (`tool-Question` dialogs, `notify`/`setStatus` states, queue updates, presentation snapshots) | One `EventSource` per visible session |

The browser treats the NDJSON stream as authoritative while
`status` is `"submitted"`/`"streaming"`: the SSE handler in
`web/app/src/lib/pi/use-pi-chat.ts` skips reducer-bound frames during an
active turn, except revision-gated `presentation` frames and the `connected`
capabilities advertisement. Outside a turn, SSE feeds the same reducer, which
is how a question raised by a background run (or another tab) appears live.

The SSE connection itself (`web/server/src/handlers/chat-events.ts`):

1. Writes a `connected` frame advertising adapter capabilities first (the
   POST `start` frame is never ring-buffered, so reconnecting clients would
   otherwise lose it).
2. Reads the cursor from the `Last-Event-ID` header or a `lastEventId` query
   parameter (the browser passes the stored cursor explicitly because manual
   reconnects create a fresh `EventSource`).
3. Drains the ring buffer on every dispatch and on connect, tagging each
   frame with `id: <seq>`; sends a `: heartbeat` comment every 15 s.

## Ring-buffer replay and resync-required

Each session owns one `RingBuffer` (`web/server/src/ring-buffer.ts`,
capacity 500, monotonic `seq` starting at 1). On reconnect the server replays
frames with `seq > lastEventId`. If the cursor predates the oldest retained
entry (`replaySince` returns `overflowed: true`), the handler emits
`{type:"state", state:{name:"agent_settled", message:"resync-required"}}`;
the client reacts to any `agent_settled` state by refetching
`GET /api/chat/session` (`loadSession`), rebuilding messages, presentation,
and queue state without starting a new turn. First-time connections (cursor
0) replay only still-pending `tool-Question` frames — answered questions stay
in the buffer without terminal frames and are filtered out by
`web/server/src/sse-replay.ts`.

## Steering and follow-up admission

While a turn is running, pressing Enter queues a *steer*; Alt+Enter queues a
*follow-up* (`use-pi-chat-messaging.ts` inspects the Alt modifier at
key-press time). Both go through `enqueueDuringStream`, which serializes
submissions behind the previous one, waits for the main turn's stream
admission (its `start` frame), then POSTs with
`streamingBehavior: "steer" | "followUp"`.

Server-side, `chooseChatStartId` lets only a queued steer/follow-up continue
the active assistant bubble (matching the mapper's `currentMessageId`); any
normal send gets a fresh id even if an interrupted run left the mapper marked
in-flight, so late deltas can never overwrite an older turn. Queued items
surface as `queue {steering, followUp}` frames (from the engine's
`session_action_update` events) that update the shell's queue badge; the
engine delivers steering between tool calls and follow-ups only after the
agent settles (`AgentSession.steer`/`followUp` in
`packages/coding-agent/src/core/agent-session.ts`).

## Abort

Stop does three things at once (`use-pi-chat.ts` `stop`): rejects the local
stream admission, aborts the fetch `AbortController`s, and POSTs
`/api/chat/abort`. The handler calls `PrimeBridge.abort`, which cancels every
pending dialog for the session (reason `user-abort`, emitting
`tool-Question` cancellation frames) and then `AgentSession.abort()`.
Deleting a session follows the same path plus sidecar cleanup.

Related pages: [Tool cards](features--tool-cards) for the rendered half of `tool`
frames, [Slash commands](features--slash-commands) for the session-command variant
of this stream, [web-server](packages--web-server) and
[web-app](packages--web-app) for layer internals, and
[ChatStreamEvent](primitives--chat-stream-event) for frame semantics.
