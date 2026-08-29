# Event mapper

Active contributors: Zachary BENSALEM

`web/server/src/event-mapper.ts` (1862 lines) contains the pure translation
layer between the Prime Agent runtime event unions and the Fleet wire format.
Given an `EventMapperState` and one `AgentConnectionEvent`, it returns zero or
more `ChatStreamEvent` frames. No I/O, no imports of the bridge or handlers:
all session-local state lives in the caller-supplied state object, which the
[PrimeBridge](packages--web-server--prime-bridge) creates per session via
`createEventMapperState`.

## Purpose

- Convert engine lifecycle, streaming, and tool events into browser-safe
  frames defined by [web-protocol](packages--web-protocol).
- Maintain per-run identity: run ids, message ids, accumulated text, tool
  parts, and reasoning steps.
- Derive the Fleet-only session presentation (`PrimeAgentSessionPresentation`:
  userBash, rlmChildren/rlmTree, refinements, goal, recap, artifactRuns) and
  emit `presentation` frames when it changes.
- Enforce the adapter contract's privacy policy: raw model thinking is never
  forwarded; only controlled `reasoning` summary frames leave the server.

The audited mapping ledger and privacy policy live in
`web/docs/architecture/fleet-adapter-contract-v1.md`
(see [daemon protocol](api--daemon-protocol)).

## Key abstractions

| Name | File path | Description |
| --- | --- | --- |
| `mapAgentConnectionEvent` | `web/server/src/event-mapper.ts` | Entry point for connection-level events (`session_event` envelope plus connection-only kinds) |
| `mapAgentSessionEvent` | `web/server/src/event-mapper.ts` | Entry point for the inner engine union; kept for tests and the presentation-rebuild path |
| `EventMapperState` / `createEventMapperState` | `web/server/src/event-mapper.ts` | Mutable per-session state: runId, messageSeq, current text/tool parts, reasoning, presentation, userBash tracking |
| `categorizeTool` | `web/server/src/event-mapper.ts` | Maps raw tool names to categories: kernel, system, question, plan, rlm, mcp, custom |
| `toPascalCase` | `web/server/src/event-mapper.ts` | Tool-name casing for frame types (`tool-Bash`), with `IPython` and short-acronym special cases |
| `createFleetErrorEnvelope` | `web/server/src/event-mapper.ts` | Heuristic error classification into a `FleetErrorEnvelope` with remediation action |
| `computeRlmExecutionTree` | `web/server/src/event-mapper.ts` | Builds the RLM node tree (depths, parent/child edges) from flat child updates |
| `normalizeDaemonQuestions` | `web/server/src/event-mapper.ts` | Canonicalizes heterogeneous daemon question payloads (question/prompt/title, camel/snake flags) |
| `toChatMessagesFromAgentMessages` | `web/server/src/event-mapper.ts` | Cold hydration: transcript `AgentMessage[]` → `ChatMessage[]` with tool results joined to calls |
| `reasoningFrame` / `REASONING_COPY` | `web/server/src/event-mapper.ts` | Controlled reasoning summary phases with fixed copy, no raw thinking content |

## Connection-level mapping

`mapAgentConnectionEvent` handles the connection seam's envelope. The engine
union arrives inside `session_event`; the connection adds kinds the engine
never had:

| `AgentConnectionEvent` | Mapped frames |
| --- | --- |
| `session_event` | delegates to `mapAgentSessionEvent` |
| `session_replaced` | `agent_settled` state + synthetic `done` with `sessionReset: true`; run state reset |
| `session_resynced` | same as `session_replaced`, plus a `presentation` frame restoring parent/RLM tree from the snapshot |
| `extension_ui_request` | one `tool` frame of type `tool-Question` (normalized questions included) for the dialog registry |
| `extension_error` | `error` frame with `EXTENSION_ERROR` envelope |
| `closed` | `error` frame only when the close carried an error |
| `side_question_event` | browser-safe `payload` frame (`sideQuestion` kind) |
| `session_status` | `presentation` frame only when a recap is present |
| `connection_status`, `heartbeats_changed` | suppressed (bookkeeping) |

Unknown connection events return `[]` so a runtime upgrade cannot break the
stream; exhaustiveness over the engine union is enforced at compile time by
the `never` check in `mapSessionSpecificEvent`'s default branch.

## Core agent-loop mapping

`mapCoreAgentEvent` covers the shared `AgentEvent` union:

- `agent_start` — `resetRun` mints a new run id
  (`run-<base36 time>-<random>`), zeroes message ids and tool parts, and
  emits `state.agent_start` plus a `reasoning` frame in phase `waiting`.
- `turn_start` / `turn_end` — `state` frames; `turn_start` moves reasoning
  to `context`.
- `message_start` — user messages become `message` frames with ids
  `${runId}-uN`; assistant messages allocate `${runId}-aN` lazily.
- `message_update` — delegates to `mapAssistantStreamEvent` for deltas.
- `message_end` — remembers the authoritative assistant message; emits a
  `message` frame only when it carries image or error parts.
- `tool_execution_start/update/end` — upserts a `ChatToolPart` keyed by
  `toolCallId` (merging partial results, duration, error envelope) and emits
  `tool` frames; start also flips reasoning to `executing`.
- `agent_end` — remembers the final assistant message, emits `payload`
  frames for runtime roles (bashExecution, custom, branchSummary,
  compactionSummary), then `reasoning: complete`, `state.agent_settled`, and
  the terminal `done` frame built by `finalizeAssistantMessage`.

`mapAssistantStreamEvent` handles the provider stream: `text_delta` appends
to `currentText` and emits a `delta` frame plus reasoning phase
`responding`; `thinking_delta` and `thinking_start` emit only the reasoning
phase `planning` and discard the content; `done` merges the terminal
assistant message (some providers send final text only there — append, never
replace, skipping the delta-equivalent suffix).

## Session-specific mapping

`mapSessionSpecificEvent` covers the rest of the `AgentSessionEvent` union.
Most cases derive presentation updates:

- `compaction_start/end` — `compaction` frames; the end frame carries
  summary, tokensBefore, firstKeptEntryId, and an error envelope run through
  `withOAuthBindingGuidance`. A successful compaction also upserts a
  `compaction` artifact into the presentation.
- `auto_retry_start/end` — `retry` frames with attempt counters and
  envelopes; reasoning moves to `recovering` or `error`.
- `session_action_update` — `queue` frame listing steering and follow-up
  text.
- `auth_stale` — `error` frame with an `AUTH_CREDENTIAL_EXPIRED` envelope.
- `rlm_child_update` — `safeRlmChild` strips non-serializable fields, the
  flat children list is folded into `computeRlmExecutionTree`, and both a
  `presentation` frame (children + tree + `rlm` artifact) and an `rlm` frame
  are emitted.
- `bash_start/output/end` — user-bash runs tracked in
  `presentation.userBash` (output appended with `truncateTail`, status
  derived from exitCode/cancelled/error) and mirrored as bash artifacts.
- `refine_complete/failed` — refinement records plus `refinement` artifacts.
- `goal_update`, `recap_update`, `session_info_changed`,
  `thinking_level_changed`, `service_tier_changed` — presentation field
  updates.
- `ipython_sent_agent_message` — remembers subagent messages per toolCallId
  (`browserSafePayload`-sanitized) and enriches the IPython tool part's
  result details.

## Reasoning privacy policy

The adapter advertises `reasoning-summary-v1` (see
[FLEET_ADAPTER_CAPABILITIES](packages--web-protocol) in web-protocol). Raw
`thinking_delta` content never becomes a wire frame and never enters the
transcript: `finalizeAssistantMessage` assembles the `done` message from
`currentText`, tool parts, images, and errors only. Instead, the mapper emits
`reasoning` frames with phase-keyed fixed copy (`waiting`, `context`,
`planning`, `executing`, `responding`, `recovering`, `complete`, `error`),
step titles/bodies from `REASONING_COPY`, timing (`startedAt`, `elapsedMs`),
and a `restingLabel`. The browser renders this as a `tool-FleetReasoning`
presentation part only when the capability is advertised.

## Error classification

`createFleetErrorEnvelope` pattern-matches error text into a
`FleetErrorEnvelope` (`code`, `message`, `isTerminal`, `remediation`):

| Code | Trigger words | Remediation |
| --- | --- | --- |
| `AUTH_CREDENTIAL_EXPIRED` | auth, stale, expired/invalid token | `open_settings_tab` |
| `RATE_LIMIT` | rate limit, 429, quota | `retry_turn` |
| `CONTEXT_OVERFLOW` | context length, maximum context, overflow | `compact_context` |
| `KERNEL_CRASH` | kernel died/crashed/restart | `restart_kernel` |
| `TOOL_TIMEOUT` | timeout, timed out | `retry_turn` |
| `UNKNOWN_ERROR` | fallback | none |

`withOAuthBindingGuidance` rewrites the raw upstream OAuth binding error
(stored credentials are endpoint-bound since upstream 0.8.0) into a
recoverable instruction to re-run `/mcp login <name>`.

## Tool categorization and payload safety

`categorizeTool` decides the browser card category: `ipython`/`jupyter` →
kernel; bash/sh/terminal plus file tools (edit, write, read, glob, grep) →
system; `tool-question*`/`question`/`ask_question` → question;
`plan*`/`todo*` → plan; `task`/`agent`/`rlm`/`subagent*` → rlm;
`mcp__server_tool` or `server/tool` → mcp with extracted `serverName`;
anything else → custom. Frame types are `tool-<PascalCase>` via `makeToolType`
(with `tool-Thinking` reserved).

`browserSafePayload` deep-copies payloads while redacting keys matching
`api[_-]?key|access[_-]?token|refresh[_-]?token|password|secret|authorization|sessionDir|fullOutputPath|harnessStatePath`
and dropping non-JSON values, so tool inputs and results forwarded to the
browser cannot leak credentials or local paths.

## Cold hydration

`toChatMessagesFromAgentMessages(messages, sessionId)` rebuilds the transcript
for `GET /api/chat/session` and `POST /api/chat/resume`:

- Message ids are positional `${sessionId}-mN`.
- Assistant and user messages map through `toChatMessageFromAssistant` /
  `toChatMessageFromUser` (text, images, and terminal error parts only).
- `toolResult` messages are joined back onto the matching `toolCallId` part
  in a preceding message; unjoined results become standalone tool frames.
- Runtime roles (`bashExecution`, `custom`, `branchSummary`,
  `compactionSummary`, others) become `payload` parts; `custom` with
  `display: false` is dropped.

## Integration points

- [PrimeBridge](packages--web-server--prime-bridge) owns one `EventMapperState` per session and
  calls `mapAgentConnectionEvent` inside its subscription; it also consumes
  `createEventMapperState`, `normalizeDaemonQuestions`, and the hydration
  helpers.
- Handlers use `normalizeSessionListRow` and hydration indirectly through the
  bridge; `handleChatPost` reads `mapperState.inRun`/`currentMessageId` via
  `chooseChatStartId`.
- Web-protocol defines every emitted type (`ChatStreamEvent`, `ChatToolPart`,
  `FleetErrorEnvelope`, presentation types).

## Entry points for modification

- New engine event: add a case to `mapCoreAgentEvent` or
  `mapSessionSpecificEvent`; the exhaustive `never` default forces a decision.
- New connection event kind: extend `mapAgentConnectionEvent`.
- New error code or remediation: extend the heuristics in
  `createFleetErrorEnvelope`.
- Anything touching privacy (reasoning phases, redaction keys) must stay
  aligned with `web/docs/architecture/fleet-adapter-contract-v1.md`.

## Key source files

| File | Notes |
| --- | --- |
| `web/server/src/event-mapper.ts` | The mapper (all functions above) |
| `web/server/src/prime-agent-presentation.ts` | `stablePresentationId`, `upsertArtifact` used for artifact ids |
| `web/server/src/__tests__/event-mapper.test.ts` | 1581-line suite covering mapping, hydration, and privacy |
| `web/docs/architecture/fleet-adapter-contract-v1.md` | Mapping ledger and reasoning privacy policy |

Back to [web server](packages--web-server).
