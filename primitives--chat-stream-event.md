# ChatStreamEvent

Active contributors: Zachary BENSALEM, kt, Mario Zechner

## Definition

`ChatStreamEvent` is the browser-facing frame union in
`web/protocol/src/chat-protocol.ts`, mirrored member-for-member by
`ChatStreamEventSchema` in `web/protocol/src/schemas/chat.ts`. A chat turn is
a stream of these frames: `start` … mixed content/lifecycle frames … `done`
(success) or `error`.

| Member | Carries |
| --- | --- |
| `start` | run-scoped assistant bubble id, `runId`, `sessionId`, optional `requestKind: "session-command"`, `adapterCapabilities` |
| `delta` | streamed answer text (`text`, optional `messageId`) |
| `tool` | one `ChatToolPart` (see lifecycle below) |
| `plan` | plan-mode state snapshot (`ChatPlanState`: mode, executing, completed/total, todos) |
| `state` | lifecycle label: `agent_start/end/settled`, `turn_start/end`, `message_start/end` (+ optional `message`) |
| `queue` | pending steering / follow-up message lists |
| `thinking` | legacy raw-thinking frame; current adapters never emit it and the reducer ignores it |
| `presentation` | durable `PrimeAgentSessionPresentation` snapshot (revision-gated): session name, goal, recap, user bash, RLM children, refinements, artifact runs |
| `message` | finalized user or image-bearing assistant message |
| `reasoning` | sanitized reasoning presentation (gated on the `reasoning-summary-v1` capability) |
| `compaction` | `phase: start \| end` progress for context compaction |
| `retry` | `phase: start \| end` auto-retry progress |
| `done` | final `runId` + terminal assistant `ChatMessage` + `sessionId` |
| `error` | failure text (+ optional `runId`) |

A turn request is answered as NDJSON on `POST /api/chat`
(`web/server/src/handlers/chat.ts`); a parallel SSE channel
(`web/server/src/handlers/chat-events.ts`) carries the same frames live and on
reconnect.

## Producer: event-mapper rules

`web/server/src/event-mapper.ts` is pure translation: per-session mapper
state (`createEventMapperState`) + `mapAgentSessionEvent(state, event) ->
ChatStreamEvent[]`. One engine event can fan out into several frames; unknown
future events map to `[]`.

- **Tool naming**: every tool becomes a PascalCase part type via
  `makeToolType(name)` — `tool-IPython` (special-cased so "IPython" keeps its
  casing), `tool-Bash`, `tool-EditFile`, `tool-Question`,
  `tool-FleetReasoning` (reserved client-side for reasoning presentations).
  Short lowercase words of ≤3 letters are uppercased ("mcp" → "MCP").
- **Message identity**: the first delta/tool/reasoning frame assigns
  `${runId}-a${n}` as `currentMessageId`; every subsequent frame carries it as
  `messageId`. `agent_end` folds accumulated text + tool parts + images into
  the terminal assistant message of the `done` frame. Providers that only
  expose final text at `message_end`/`done` get it appended (suffix-skipping)
  rather than replacing earlier deltas.
- **Session-specific engine events** (`AgentSessionEvent` extras in
  `packages/coding-agent/src/core/agent-session.ts`) drive presentation:
  `rlm_child_update`, `recap_update`, `bash_start/output/end`,
  `goal_update`, `refine_complete/failed`, `session_info_changed`,
  `thinking_level_changed`, compaction/retry pairs, `auth_stale` (as an error
  frame), and `session_action_update` (as `queue`). Presentation frames bump a
  monotonic `revision`; `prime-bridge.ts` persists each one.
- Error strings pass through `withOAuthBindingGuidance()` so stale-MCP-OAuth
  failures read as recovery steps.

## Consumers

- **Turn stream** (`POST /api/chat`): the browser reads NDJSON lines from the
  response body; `done`/`error` close it.
- **SSE channel** (`GET /api/chat/events?sessionId=`): first frame is
  `connected` (capabilities advertisement); then ring-buffered frames with
  monotonically increasing `id:` seq values; heartbeats keep proxies open.
- **Reducer**: `applyChatStreamEvent(transition, event)` in
  `web/app/src/lib/pi/chat-stream-state.ts` folds frames into a
  `ChatStreamSnapshot` (messages, queue, activity label, presentation,
  capabilities). Notable rules: presentation frames apply only when their
  revision increases; `delta`/`tool`/`reasoning` reconcile the placeholder
  bubble id with the mapper's id before mutating; `done` merges the final
  message, clears the queue and activity label; legacy `thinking` is dropped.
- **Live hook**: `web/app/src/lib/pi/use-pi-chat.ts` additionally special-cases
  late `tool-Question` parts (dedupe into standalone messages) and reacts to
  `state.agent_settled` (including resync) by refetching `/api/session`.
  Tool-part insertion itself goes through
  `web/app/src/lib/pi/chat-message-helpers.ts` (`upsertToolPart` merges by
  type + `toolCallId`).

## Frame lifecycle for a tool part

One tool call maps to three engine events (`tool_execution_start/update/end`)
and up to three `tool` frames sharing a `toolCallId`; the mapper's
`upsertCurrentToolPart` merges them server-side, and the browser's
`upsertToolPart` merges again client-side:

```mermaid
sequenceDiagram
    participant E as AgentSession event
    participant M as event-mapper
    participant B as chat-stream-state reducer

    E->>M: tool_execution_start (args)
    M-->>B: {type:"tool", part:{state:"input-streaming", input}}
    E->>M: tool_execution_update (partialResult)*
    M-->>B: {type:"tool", part:{state:"input-streaming", result}}
    E->>M: tool_execution_end (isError?)
    M-->>B: {type:"tool", part:{state:"output-available"| "output-error", output, result}}
```

Terminal states are exactly `output-available` or `output-error`; hydration
from transcripts produces the same pair, so cards render identically live or
replayed. The `reasoning` frames interleaved above come from the same mapper
state machine (phases waiting → context → planning → executing → responding →
recovering → complete/error).

## Resync-required escape hatch

Every dispatched frame lands in a per-session ring buffer
(`web/server/src/ring-buffer.ts`, capacity 500). On SSE reconnect the handler
replays frames with `seq > Last-Event-ID`; if the cursor predates the oldest
retained entry (`RingBuffer.replaySince → overflowed`), the server emits a
synthetic `{type:"state", state:{name:"agent_settled",
message:"resync-required"}}` frame (`chat-events.ts`). The browser treats any
`agent_settled` as "server asked us to resync": it refetches
`loadSession({sessionId})`, rebuilds messages from hydration plus persisted
plan presentations, and resets queue/activity state without starting a new
turn (`use-pi-chat.ts`). This keeps reconnects correct after long turns or
server restarts, at the cost of one full transcript fetch.

Related: [AgentMessage](primitives--agent-message),
[streaming-chat](features--streaming-chat),
[web-protocol package page](packages--web-protocol).
