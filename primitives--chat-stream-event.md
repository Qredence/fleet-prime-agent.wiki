# ChatStreamEvent

Active contributors: Zachary BENSALEM

`ChatStreamEvent` is the discriminated union of every frame that crosses the
wire between the adapter server and the browser. It is defined in
`web/protocol/src/chat-protocol.ts` alongside the `ChatMessage` /
`ChatMessagePart` model in `web/protocol/src/chat-types.ts`, and validated by
zod schemas in `web/protocol/src/schemas/chat.ts` (re-exported from
`web/protocol/src/chat-protocol.zod.ts`).

Frames travel over two transports:

- `POST /api/chat` streams one turn as NDJSON, one JSON frame per line.
- `GET /api/chat/events?sessionId=` is a session-wide SSE channel for
  out-of-turn pushes, with ring-buffer replay via `Last-Event-ID`.

See [Web API](api--web-api) for the endpoint reference and
[Streaming chat](features--streaming-chat) for the browser transport.

## Frame types

The union is discriminated on `type`. Exact members, as declared in
`chat-protocol.ts`:

| Frame `type` | Key fields | When emitted |
| --- | --- | --- |
| `start` | `id`, `runId`, `sessionId`, `requestKind?`, `sessionReset?`, `diagnostics?`, `adapterCapabilities?` | Written by the `POST /api/chat` handler itself before the prompt fires. Never ring-buffered. `id` is a fresh UUID, or the in-flight assistant message id when a queued steer/follow-up continues the active bubble. |
| `delta` | `text`, `messageId?` | Per provider `text_delta` while the assistant answer streams. |
| `tool` | `part: ChatToolPart`, `messageId?` | On tool execution start/update/end, extension UI requests (`tool-Question`), and IPython subagent messages. |
| `rlm` | `child: PrimeAgentRlmChild`, `tree?: PrimeAgentRlmTree` | On `rlm_child_update`; accompanies a `presentation` frame carrying the same tree. |
| `plan` | `mode`, `executing`, `completed`, `total`, `message?`, `state: ChatPlanState` | Declared in the union and reducer; the current server mapper does not emit it (plan state reaches the browser as `tool-PlanWrite` parts). The reducer stores `event.message` as `planLabel`. |
| `state` | `state: { name, message? }` with `name` one of `agent_start`, `agent_end`, `agent_settled`, `turn_start`, `turn_end`, `message_start`, `message_end` | Lifecycle markers from engine events. `agent_settled` with `message: "resync-required"` is also synthesized by the SSE handler on ring-buffer overflow. |
| `queue` | `steering: string[]`, `followUp: string[]` | On `session_action_update`; replaces the whole queue snapshot. |
| `thinking` | `phase?` (`start`/`delta`/`end`), `text`, `messageId?` | Legacy raw provider thinking. Current adapters never emit it (the `reasoning-summary-v1` privacy policy keeps raw thinking off the wire) and browser reducers ignore it. |
| `presentation` | `sessionId`, `presentation: PrimeAgentSessionPresentation` | Whenever server-side session detail changes (user Bash, RLM, refinements, goals, recap, artifacts, name/tier). See [Session presentation](primitives--session-presentation). |
| `message` | `message: ChatMessage` | Full user messages (`message_start`) and assistant messages that carry image or error parts (`message_end`). |
| `payload` | `part: ChatPayloadPart`, `messageId?` | Browser-safe runtime payloads: non-standard transcript roles (bashExecution, custom, branchSummary, compactionSummary), side questions. |
| `reasoning` | `presentation: ChatReasoningPresentation`, `messageId?` | Controlled progress labels under the `reasoning-summary-v1` capability. Phases: `waiting`, `context`, `planning`, `executing`, `responding`, `recovering`, `complete`, `error`. Raw thinking text is never forwarded. |
| `compaction` (phase `start`) | `reason` | On `compaction_start`. |
| `compaction` (phase `end`) | `reason`, `aborted`, `willRetry`, `summary?`, `tokensBefore?`, `firstKeptEntryId?`, `errorMessage?`, `error?` | On `compaction_end`; also upserts a `compaction` artifact into the presentation. |
| `retry` (phase `start`) | `attempt`, `maxAttempts`, `delayMs`, `errorMessage?`, `error?` | On `auto_retry_start`. |
| `retry` (phase `end`) | `success`, `attempt`, `finalError?`, `error?` | On `auto_retry_end`. |
| `done` | `runId`, `message: ChatMessage`, `sessionId`, `requestKind?`, `sessionReset?`, `presentation?` | Terminal success frame. Emitted by the mapper on `agent_end`; the POST handler decorates it with the latest presentation. A synthetic `done` with `sessionReset: true` marks session replacement/resync. |
| `error` | `message`, `runId?`, `code?: FleetErrorCode`, `error?: FleetErrorEnvelope` | Terminal failure frame: engine close errors, extension errors, stale auth, prompt failures. |

One more frame crosses the SSE channel but is not a member of the union:
`ChatConnectedFrame` (`{ type: "connected", sessionId, adapterCapabilities? }`)
is written as the first SSE event so reconnecting clients re-learn adapter
capabilities (the `start` frame that normally carries them is never
ring-buffered).

`FleetErrorEnvelope` standardizes errors: `code` is one of
`AUTH_CREDENTIAL_EXPIRED`, `AUTH_MISSING`, `KERNEL_CRASH`, `KERNEL_TIMEOUT`,
`CONTEXT_OVERFLOW`, `BUDGET_EXCEEDED`, `TOOL_TIMEOUT`, `RATE_LIMIT`,
`NETWORK_DISCONNECTED`, `EXTENSION_ERROR`, `SESSION_ABORTED`, `UNKNOWN_ERROR`,
with optional `provider`, `isTerminal`, and a `remediation` hint
(`open_settings_tab`, `restart_kernel`, `retry_turn`, `compact_context`,
`expand_budget`, `reconnect`). `createFleetErrorEnvelope` in
`web/server/src/event-mapper.ts` classifies by error-message content.

Adapter capabilities are advertised as
`FLEET_ADAPTER_CAPABILITIES = { protocolVersion: 1, schemaRevision: 1, features: ["reasoning-summary-v1"] }`.
The shape is forward-tolerant: consumers only gate on features they know.

## ChatMessage and ChatMessagePart

Defined in `web/protocol/src/chat-types.ts`.

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | `string` | Stable message identity. See [Identity and dedup](#identity-and-dedup-rules). |
| `role` | `"user" \| "assistant"` | The only two wire roles; runtime-only transcript roles are converted to `assistant` payload parts. |
| `parts` | `Array<ChatMessagePart>` | Ordered renderable parts. |
| `createdAt` | `Date \| string \| number` (optional) | Engine timestamp when known. |
| `source` | `"local"` (optional) | Web-only echo marker for messages synthesized by slash/session-command handlers; never persisted and never sent to the agent. |
| `experimental_attachments` | array (optional) | AI-SDK-compatible attachment passthrough. |
| `[key: string]: unknown` | passthrough | Extra fields (e.g. the browser's `optimistic` flag) survive validation. |

Part variants:

| Part | Fields | Notes |
| --- | --- | --- |
| `text` | `text` | Streamed deltas append to the first text part. |
| `error` | `title?`, `message` | Rendered inline; produced from assistant `stopReason` `error`/`aborted` and tool errors. |
| `image` | `url`, `mimeType?`, `alt?` | The mapper encodes engine image blocks as `data:` URLs. |
| `payload` | `id?`, `kind`, `title`, `text?`, `payload?` | Browser-safe view of runtime payloads the TUI renders inline. The mapper redacts keys matching `PRIVATE_PAYLOAD_KEY` (api keys, tokens, passwords, session paths) to `"[redacted]"`. |
| tool (`type: "tool-*"`) | `category?`, `toolName?`, `serverName?`, `toolCallId?`, `state?`, `input?`, `output?`, `result?`, `durationMs?`, `error?` | Tool parts carry a synthetic `type` of `tool-<PascalCaseName>` (`toPascalCase` special-cases `IPython` and uppercases short acronyms). `category` comes from `categorizeTool`: `kernel`, `system`, `mcp`, `rlm`, `plan`, `question`, `custom`. Tool card rendering is covered by [Tool cards](features--tool-cards). |

Reasoning presentations are stored in the transcript as tool parts of type
`tool-FleetReasoning` with `toolCallId` `${messageId}-reasoning` and the
`ChatReasoningPresentation` in `input`.

## Zod validation

Schemas live under `web/protocol/src/schemas/`; `schemas/shared.ts` registers
the zod-to-openapi `.openapi()` extension before any other fragment module
loads. `chat-protocol.zod.ts` is a re-export barrel.

- `ChatStreamEventSchema` is a `z.union` of 18 frame schemas: start, delta,
  tool, rlm, plan, state, queue, thinking, presentation, message, payload,
  reasoning, compaction start/end, retry start/end, done, error.
- `ChatMessageSchema`, `ChatToolPartSchema`, and `ChatPayloadPartSchema` are
  `.passthrough()` so unknown fields survive round trips.
- `ChatRequestSchema` caps `attachments` at 16 entries and uses `superRefine`
  to enforce the 100 MiB per-turn upload limit (`MAX_TURN_ATTACHMENT_BYTES`
  from `web/protocol/src/fleet-contract.ts`).
- `SessionIdSchema`/`ProjectIdSchema` (fleet-contract.ts) constrain ids to
  `^[A-Za-z0-9][A-Za-z0-9._:-]*$`, max 160 chars.
- Handlers validate request bodies (e.g. `ChatRequestSchema` in
  `web/server/src/handlers/chat.ts`); presentation state is validated on both
  load (`safeParse`) and write (`parse`) in
  `web/server/src/prime-agent-presentation.ts`.

## Frame flow

1. The engine emits `AgentConnectionEvent` / `AgentSessionEvent` on the
   session's connection.
2. `mapAgentConnectionEvent` in `web/server/src/event-mapper.ts` is a pure
   function over per-session `EventMapperState` and returns zero or more
   `ChatStreamEvent` frames. It owns run/message ids, text accumulation, tool
   part merging, the reasoning phase machine (`REASONING_COPY` labels only,
   never raw thinking), and presentation upserts.
3. The `PrimeBridge` connection subscription (`web/server/src/prime-bridge.ts`)
   receives the frames. `presentation` frames trigger a persisted write; every
   frame goes to `#dispatch`, which pushes it into the per-session `RingBuffer`
   (default capacity 500, monotonically increasing `seq`) and notifies all
   registered listeners.
4. The NDJSON turn stream (`handlers/chat.ts`) subscribed to the bridge writes
   each frame as one JSON line and closes the response on a terminal `error`
   or non-reset `done`. The SSE channel (`handlers/chat-events.ts`) replays
   buffered frames after `connected`, honors `Last-Event-ID`, and emits the
   `resync-required` settle frame when the replay cursor fell off the buffer.
   Replay filtering (`web/server/src/sse-replay.ts`): first-time clients only
   receive still-pending `tool-Question` frames, since answered questions stay
   in the buffer without a terminal frame.
5. The browser reducer `applyChatStreamEvent` in
   `web/app/src/lib/pi/chat-stream-state.ts` folds frames into a
   `ChatStreamSnapshot` (messages, queue, presentation, labels, capabilities).
   Notable rules: `done` with `sessionReset` is dropped so an in-flight bubble
   survives reattachment; `thinking` frames are ignored; `presentation` applies
   only if `revision` increased; `reasoning` applies only when capabilities
   include `reasoning-summary-v1`; on `done`, legacy thinking parts are
   stripped and streamed `tool-FleetReasoning`/`payload` parts are carried
   forward if the terminal message lacks them.

Transport details and hook wiring are in
[Streaming chat](features--streaming-chat).

## Identity and dedup rules

| Key | Format | Rule |
| --- | --- | --- |
| Run id | `run-<base36 timestamp>-<random>` from `resetRun` | Generated on `agent_start`; echoed in `start`, `done`, `error`, and reasoning frames. The POST handler writes `"pending"` in `start` if no run is in flight yet. |
| Assistant message id | `${runId}-a${seq}` | Allocated by the mapper on first content. The `start` frame id (usually a fresh UUID) is renamed to the streamed id once by the reducer (`reconcileAssistantId`). |
| User message id | `${runId}-u${n}` | The reducer rebinds the locally created optimistic user message to the server id. |
| Hydrated message id | `${sessionId}-m${index}` | Positional ids from `toChatMessagesFromAgentMessages` for cold loads. Compaction shifts these, so plan presentations are invalidated on `compaction_end`. |
| `toolCallId` | Engine-provided | Server-side `upsertCurrentToolPart` and browser-side `upsertToolPart` both merge tool frames by `type` + `toolCallId`. It is also the dialog key in `PendingDialogRegistry`, so SSE replay dedups `tool-Question` frames against still-pending dialogs. |
| Presentation `revision` | Integer, incremented by `emitPresentation` | Monotonic per session; the browser discards frames whose revision is not greater than the current one. |
| Ring buffer `seq` | Integer, per session, never reused after clear | SSE clients resume with `Last-Event-ID`; the server replays entries strictly greater. Falling behind the oldest entry triggers `resync-required`. |
| Payload part identity | `id` if present, else `kind` + `title` | Browser `upsertPayloadPart` merges on this key. |
| Reasoning part identity | `${messageId}-reasoning` | Stored as a `tool-FleetReasoning` part so repeated `reasoning` frames upsert instead of duplicate. |

## Key source files

| File | Role |
| --- | --- |
| `web/protocol/src/chat-protocol.ts` | `ChatStreamEvent` union, `ChatConnectedFrame`, error envelopes, capabilities, plan/queue/reasoning types. |
| `web/protocol/src/chat-types.ts` | `ChatMessage`, `ChatMessagePart` variants, `ChatToolCategory`, `ChatStatus`. |
| `web/protocol/src/chat-protocol.zod.ts` | Re-export barrel for all zod schemas. |
| `web/protocol/src/schemas/chat.ts` | Per-frame and per-type zod schemas with OpenAPI metadata. |
| `web/protocol/src/schemas/shared.ts` | Shared enums (`ChatModeSchema`, `ChatThinkingLevelSchema`, ...) and the patched zod instance. |
| `web/protocol/src/fleet-contract.ts` | `SessionIdSchema`, `ProjectIdSchema`, attachment limits. |
| `web/server/src/event-mapper.ts` | Pure engine-event to frame mapping, run/message/tool identity, payload redaction, error classification. |
| `web/server/src/prime-bridge.ts` | Dispatch into ring buffer + listeners, presentation persistence, capability advertisement. |
| `web/server/src/ring-buffer.ts` | 500-frame seq-numbered buffer with `replaySince` overflow detection. |
| `web/server/src/sse-replay.ts` | Replay normalization and pending-question filtering. |
| `web/server/src/handlers/chat.ts` | NDJSON turn stream, `start` frame emission, `done` decoration and fallback. |
| `web/server/src/handlers/chat-events.ts` | SSE channel, `connected` frame, Last-Event-ID replay, `resync-required`. |
| `web/app/src/lib/pi/chat-stream-state.ts` | Browser reducer `applyChatStreamEvent` and snapshot model. |
| `web/app/src/lib/pi/chat-message-helpers.ts` | Part append/upsert helpers used by the reducer. |
| `web/app/src/lib/pi/use-pi-chat.ts` | SSE consumer with out-of-turn push handling. |

## Related pages

- [Session presentation](primitives--session-presentation) for the `presentation` frame's payload
- [Primitives index](primitives)
- [Web protocol package](packages--web-protocol)
- [Streaming chat](features--streaming-chat)
- [Tool cards](features--tool-cards)
- [Web API](api--web-api)
