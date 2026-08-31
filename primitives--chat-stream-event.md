# Chat stream event

**Active contributors:** Zachary BENSALEM

## What it is

`ChatStreamEvent` is the discriminated union (tagged by `type`) defined in `web/protocol/src/chat-protocol.ts` — one JSON object per `\n`-terminated line — for every frame Fleet sends from server to browser. It is the frame format of both transports: the `POST /api/chat` turn stream (`Content-Type: application/x-ndjson; charset=utf-8`) and the `GET /api/chat/events` SSE channel. The Zod schema is `ChatStreamEventSchema` in `web/protocol/src/schemas/chat.ts`, re-exported from `web/protocol/src/chat-protocol.zod.ts`. Every member type:

| `type` | Payload | Notes |
| --- | --- | --- |
| `start` | `id`, `runId`, `sessionId`, optional `requestKind` (`"session-command"`), `sessionReset`, `diagnostics`, `adapterCapabilities` | First frame of every turn (`ChatStartEvent`). |
| `delta` | `text`, optional `messageId` | High-frequency assistant text deltas. |
| `tool` | `part: ChatToolPart`, optional `messageId` | Tool card upserts; parts move `input-streaming` → `output-available` / `output-error`. |
| `rlm` | `child: PrimeAgentRlmChild`, optional `tree` | RLM subagent progress. |
| `plan` | `mode`, `executing`, `completed`, `total`, optional `message`, `state` | Plan-mode todo progress. |
| `state` | `state: { name: agent_start \| agent_end \| agent_settled \| turn_start \| turn_end \| message_start \| message_end, message? }` | Lifecycle signals; `agent_settled` doubles as the overflow resync frame on SSE. |
| `queue` | `steering[]`, `followUp[]` | Queued prompt lists for the composer. |
| `thinking` | `phase?`, `text`, `messageId?` | Legacy live-thinking frame; current adapters never emit it and browser reducers ignore it. |
| `presentation` | `sessionId`, `presentation` | Full session presentation snapshot (see [session presentation](primitives--session-presentation)). |
| `message` | `message: ChatMessage` | Whole-message upsert (user echo, finalized assistant). |
| `payload` | `part: ChatPayloadPart`, optional `messageId` | Inline payload the Prime Agent TUI would render. |
| `reasoning` | `presentation: ChatReasoningPresentation`, optional `messageId` | Fleet's step-label progress card. |
| `compaction` | phase `start` (`reason`) or phase `end` (`reason`, `aborted`, `willRetry`, optional `summary`, `tokensBefore`, `firstKeptEntryId`, `errorMessage`, `error`) | Context compaction progress. |
| `retry` | phase `start` (`attempt`, `maxAttempts`, `delayMs`, …) or phase `end` (`success`, `attempt`, `finalError?`, …) | Auto-retry progress. |
| `done` | `runId`, `message`, `sessionId`, optional `requestKind`, `sessionReset`, `presentation` | Terminal success frame. |
| `error` | `message`, optional `runId`, `code`, `error: FleetErrorEnvelope` | Terminal failure frame. |

## Lifecycle

A turn runs `start` → mixed body → `done` or `error`:

1. The `POST /api/chat` handler validates the request, resolves or resumes the session on the bridge, and immediately writes the `start` frame (with `adapterCapabilities: FLEET_ADAPTER_CAPABILITIES`). Session slash-commands mark `requestKind: "session-command"` and complete with a synthetic local-echo `done`.
2. While the engine runs, `web/server/src/event-mapper.ts` translates engine events into frames: `agent_start`/`turn_start` produce `state` + `reasoning`; `text_delta` produces `delta`; `tool_execution_*` produce `tool` upserts; `message_end`/`agent_end` produce `message`/`payload`; `compaction_start`/`compaction_end`, `auto_retry_start`/`auto_retry_end`, `rlm_child_update`, `bash_start`/`bash_output`/`bash_end`, `refine_complete`/`refine_failed`, and `session_action_update` produce their respective frames. Presentation changes emit a `presentation` frame and are also attached to the terminal `done`.
3. `web/server/src/prime-bridge.ts` `#dispatch` pushes every frame into the per-session ring buffer (capacity 500) and to live listeners; the turn stream forwards frames for its session, closing on the first terminal `done` (non-`sessionReset`) or `error`.
4. On the SSE channel, `GET /api/chat/events` writes a `connected` frame first (carrying `adapterCapabilities`), then replays ring-buffer entries as `id: <seq>` events, and pushes live frames as they dispatch.

## How code interacts with it

Producers: `web/server/src/handlers/chat.ts` (turn stream, `start`, synthetic `done`), `web/server/src/event-mapper.ts` (all engine-to-frame mapping), `web/server/src/prime-bridge.ts` (dispatch + ring buffer), `web/server/src/pending-dialogs.ts` (`tool-Question` tool frames and timeout error frames), `web/server/src/sse-replay.ts` (replay filtering/normalization).

Consumers: `web/app/src/lib/pi/chat-fetch.ts` (`readChatStream` decodes NDJSON lines), `web/app/src/lib/pi/chat-stream-state.ts` (`applyChatStreamEvent` reducer), `web/app/src/lib/pi/use-pi-chat.ts` (SSE `EventSource`, `Last-Event-ID` reconnect, resync on `agent_settled`), and the rendering layer in `web/design/src/components/product/`.

## Invariants

- A turn always begins with `start` and ends with exactly one terminal `done` (success) or `error` frame; the turn stream closes on the terminal frame.
- `start` frames are never ring-buffered; a reconnecting SSE client gets capabilities from the `connected` frame instead.
- Zod validation on the client is selective: structural frames (`start`, `done`, `error`, `plan`, `state`, `tool`, `queue`, `reasoning`, `compaction`, `retry`, `payload`) are parsed with `ChatStreamEventSchema`; `delta` and legacy frames take a fast path (`JSON.parse` only) for throughput (`web/app/src/lib/pi/chat-fetch.ts`).
- Messages with `source: "local"` are web-only echoes from slash handlers — never persisted, never sent to the engine (`web/protocol/src/chat-types.ts`).
- `presentation` frames and `done.embedded presentation` carry a monotonic `revision`; the client drops frames whose revision does not advance (see [session presentation](primitives--session-presentation)).
- SSE replay is idempotent and ordered by per-session monotonic `seq`; a client that falls out of the ring buffer receives a `state` frame with `name: "agent_settled"` and `message: "resync-required"` and must refetch the session.

## Key source files

| File | Role |
| --- | --- |
| `web/protocol/src/chat-protocol.ts` | The `ChatStreamEvent` union and every member type. |
| `web/protocol/src/schemas/chat.ts` | `ChatStreamEventSchema` and per-member Zod schemas. |
| `web/server/src/event-mapper.ts` | Engine event → frame translation. |
| `web/server/src/handlers/chat.ts` | Turn stream: `start` frame, forwarding, terminal close. |
| `web/server/src/prime-bridge.ts` | `#dispatch` into ring buffer + listeners. |
| `web/server/src/ring-buffer.ts` | Per-session replay buffer with monotonic `seq`. |
| `web/server/src/handlers/chat-events.ts` | SSE channel: `connected`, replay, overflow resync, 15 s heartbeat. |
| `web/app/src/lib/pi/chat-fetch.ts` | NDJSON reader with selective Zod validation. |
| `web/app/src/lib/pi/chat-stream-state.ts` | Client reducer over stream events. |

## Where next

- [Web API](api--web-api) — the endpoints that carry these frames.
- [Web server event mapper](packages--web-server--event-mapper) — how engine events become frames.
- [Streaming chat](features--streaming-chat) — the user-facing behavior.
- [Session presentation](primitives--session-presentation) — the revisioned state embedded in `done`.
