# event-mapper: daemon events to chat frames

## Active contributors

- Zachary BENSALEM

## Purpose

`web/server/src/event-mapper.ts` is the pure translation layer between the engine and the browser. It converts one upstream `AgentConnectionEvent` into zero or more `ChatStreamEvent` frames from the [chat protocol](packages--web-protocol), and converts persisted `AgentMessage` transcripts into hydrated `ChatMessage` arrays. It has no I/O and no references to the bridge or HTTP: all session-local state lives in an `EventMapperState` created per session by `createEventMapperState`.

Everything the browser renders — deltas, tool cards, reasoning phases, RLM children, compaction, retries — is shaped here.

## Key abstractions

- `EventMapperState` — per-session accumulator: `runId`, `currentMessageId`, `currentText`, `currentToolParts`, reasoning steps/phase, `userMessages`, `inRun`, and the live `presentation`.
- `mapAgentConnectionEvent` — the entry point the bridge subscribes to; handles the connection-level envelope kinds.
- `mapAgentSessionEvent` — the inner union entry point (core agent events + session-specific events), kept for mapper tests and transcript rebuilds.
- `categorizeTool` — maps a raw tool name to `{ category, toolName, serverName }` with categories `kernel`, `system`, `question`, `plan`, `rlm`, `mcp`, `custom`; MCP tools (`mcp__server_tool` or names containing `/`) are split into server + tool.
- `makeToolType` — tool part frame type `tool-<PascalCase(name)>` (`ipython` becomes `tool-IPython`, thinking becomes `tool-Thinking`).
- `createFleetErrorEnvelope` — heuristic error classification into `FleetErrorEnvelope` codes.
- `normalizeDaemonQuestions` / `normalizedQuestionsToClarification` / `normalizedQuestionsToWire` — canonicalization of heterogeneous daemon question shapes.
- `toChatMessagesFromAgentMessages` — transcript hydration with positional ids and tool-result joining.
- `computeRlmExecutionTree` — builds `PrimeAgentRlmTree` (nodes, depths, root children) from flat `PrimeAgentRlmChild` records.
- `browserSafePayload` / `PRIVATE_PAYLOAD_KEY` — recursive payload redaction of keys matching `api key`, `access/refresh token`, `password`, `secret`, `authorization`, `sessionDir`, `fullOutputPath`, `harnessStatePath` to `"[redacted]"`.
- `withOAuthBindingGuidance` — rewrites the upstream "Stored OAuth credentials are not bound to ..." error into a recovery instruction for MCP re-login.

## How it works

### Layers of the mapping

`mapAgentConnectionEvent` dispatches on the connection-level envelope, then `session_event` unwraps into the engine-internal `AgentSessionEvent` union:

```mermaid
graph TD
    Daemon["Daemon AgentConnectionEvent"] --> SE["session_event"]
    Daemon --> REPL["session_replaced / session_resynced"]
    Daemon --> EXT["extension_ui_request"]
    Daemon --> ERREXT["extension_error"]
    Daemon --> CLOSED["closed"]
    Daemon --> SIDE["side_question_event"]
    Daemon --> STATUS["session_status"]
    Daemon --> MISC["connection_status / heartbeats_changed (suppressed)"]
    SE --> CORE["mapCoreAgentEvent (AgentEvent)"]
    SE --> SPEC["mapSessionSpecificEvent (AgentSessionEvent)"]
    CORE --> FRAMES["ChatStreamEvent frames"]
    SPEC --> FRAMES
    REPL --> FRAMES
    EXT --> FRAMES
    ERREXT --> FRAMES
    CLOSED --> FRAMES
    SIDE --> FRAMES
    STATUS --> FRAMES
```

### Daemon session events and their mapped outputs

Core agent-loop events (`AgentEvent` from `@earendil-works/pi-agent-core`):

| Daemon event | Mapped output |
| --- | --- |
| `agent_start` | `state: agent_start` + reasoning phase `waiting` |
| `agent_end` | payload frames for runtime roles, reasoning `complete`, `state: agent_settled`, terminal `done` with the finalized message |
| `turn_start` / `turn_end` | `state: turn_start` / `state: turn_end`, reasoning `context` on start |
| `message_start` | user messages become a `message` frame; assistant messages open the current message id |
| `message_update` | delegates to `mapAssistantStreamEvent` (below) |
| `message_end` | authoritative final assistant message; emits a `message` frame only when it carries images or errors |
| `tool_execution_start` / `tool_execution_update` / `tool_execution_end` | upserted `tool` part frames with states `input-streaming` then `output-available` / `output-error` |

Assistant streaming sub-events (`AssistantMessageEvent`): `start` and `text_delta` allocate the run-scoped assistant message id and emit reasoning `responding` + `delta` frames; `thinking_delta`/`thinking_start` emit reasoning `planning`; `done` records the authoritative terminal message (append semantics so earlier run text is preserved); `text_start`/`text_end`/`toolcall_*`/`error`/`thinking_end` are absorbed.

Session-specific events (`AgentSessionEvent` extensions):

| Daemon event | Mapped output |
| --- | --- |
| `compaction_start` / `compaction_end` | reasoning `recovering` + `compaction` frames; `compaction_end` also emits a `compaction` presentation artifact |
| `auto_retry_start` / `auto_retry_end` | reasoning `recovering` + `retry` frames with attempt counters and error envelopes |
| `session_action_update` | `queue` frame (`steering`, `followUp`) |
| `auth_stale` | reasoning `error` + `error` frame asking the user to re-authenticate |
| `ipython_sent_agent_message` | remembers subagent messages per `toolCallId` (later merged into tool `output`/`result` details as `sentAgentMessages`) and emits a `tool-IPython` frame plus a `state` note |
| `session_info_changed` / `thinking_level_changed` / `service_tier_changed` | `presentation` frames updating session name / thinking level / service tier |
| `rlm_child_update` | `presentation` frame (children + computed tree + `rlm` artifact) and an `rlm` frame |
| `recap_update` | `presentation` frame with recap (+ `recap` artifact) |
| `bash_start` / `bash_output` / `bash_end` | user-bash presentation entries and `bash` artifacts (output truncated via `truncateTail`) |
| `refine_complete` / `refine_failed` | `presentation` frames appending to `refinements` (+ `refinement` artifacts) |
| unknown future events | silently ignored (forward-compatible) |

Connection-level kinds beyond `session_event`:

- `session_replaced` (runtime rebuilt via new/switch/fork/import) and `session_resynced` (snapshot reattached after daemon recovery): reset the run and emit a synthetic `done` with `sessionReset: true`; resyncs also rebuild parent/RLM presentation state from the snapshot.
- `extension_ui_request`: forwarded as a `tool-Question` tool frame (`input.kind: "extension"`) for the bridge's dialog registry to resolve.
- `extension_error` and `closed` (with error): `error` frames carrying `EXTENSION_ERROR` or a classified envelope.
- `side_question_event`: a browser-safe `payload` part (`sideQuestion`).
- `session_status`: `presentation` recap update when a recap is present; heartbeats and clean closes are bookkeeping only.
- `connection_status` / `heartbeats_changed`: suppressed.

### Phases of a turn

A run (`resetRun` on `agent_start`) produces a fresh `runId` (`run-<timestamp36>-<rand>`) and message sequence. The reasoning presentation walks the controlled phases `waiting`, `context`, `planning`, `executing`, `responding`, `recovering`, then `complete` (or `error`) — each with fixed user-facing copy from `REASONING_COPY` (e.g. `waiting` shows "Preparing run", `recovering` "Recovering after retry"). Steps accumulate in `state.reasoningSteps`; each `reasoning` frame carries `phase`, `steps`, `streaming`, `startedAt`, `elapsedMs`, and a `restingLabel`. Detailed model thinking is deliberately excluded from the transcript; only these controlled labels reach the browser.

### Tool-call lifecycle states

A tool part (`ChatToolPart`) moves through exactly these states:

1. `input-streaming` — set on `tool_execution_start` (and refreshed by `tool_execution_update` with `partialResult`).
2. `output-available` — on `tool_execution_end` success, with `output`/`result`, optional `durationMs`.
3. `output-error` — on `tool_execution_end` with `isError`, plus a `FleetErrorEnvelope` extracted by `extractToolErrorText` (checks `error`, `stderr`, `message`, `details`, then content blocks).

Parts are upserted per `toolCallId` in `currentToolParts` and merged into the finalized assistant message on `done`. The same states apply when hydrating persisted transcripts, where `toolResult` messages are joined back to their call by `toolCallId` search across emitted messages.

### Error classification

`createFleetErrorEnvelope` maps message text to codes: `AUTH_CREDENTIAL_EXPIRED` (terminal, remediation `open_settings_tab`), `RATE_LIMIT` (`retry_turn`), `CONTEXT_OVERFLOW` (`compact_context`), `KERNEL_CRASH` (`restart_kernel`), `TOOL_TIMEOUT` (`retry_turn`), else `UNKNOWN_ERROR`. `EXTENSION_ERROR` is produced by the connection-level `extension_error` case, and `NETWORK_DISCONNECTED` is added by `wrapApiHandler` in `web/server/src/wrap-api-handler.ts` for daemon transport failures.

### Transcript hydration

`toChatMessagesFromAgentMessages` assigns positional ids `${sessionId}-m<N>` (these are the ids plan sidecars key on), maps `user`/`assistant` messages, turns `toolResult` messages into attached tool outputs, and converts engine runtime roles into payload parts: `bashExecution`, `custom` (skipped when `display: false`), `branchSummary`, and `compactionSummary`.

## Integration points

- [prime-bridge](packages--web-server--prime-bridge) — creates the per-session `EventMapperState` and feeds it every connection event inside the bridge's subscription.
- [chat protocol](packages--web-protocol) — every emitted frame is a `ChatStreamEvent`; the frame union is documented in [chat stream event](primitives--chat-stream-event).
- [streaming chat](features--streaming-chat) — the frames produced here are what NDJSON and SSE carry.
- [tool cards](features--tool-cards) — the `tool-<Name>` frame types and lifecycle states drive the cards.
- [openui artifacts](features--openui-artifacts) and [session presentation](features--session-presentation) — presentation frames and artifact upserts originate here.
- [managed kernels](features--managed-kernels) — kernel tool categorization and `ipython_sent_agent_message` handling.

## Entry points for modification

- New engine event: add a case to `mapSessionSpecificEvent` (or `mapCoreAgentEvent`); the `default` branch ignores future events, so unknown kinds never break the stream.
- New tool family: extend `categorizeTool`; `makeToolType` derives the frame type automatically.
- New error signature: extend `createFleetErrorEnvelope` (or add a targeted rewriter like `withOAuthBindingGuidance`).
- New payload redaction: extend `PRIVATE_PAYLOAD_KEY`.
- Mapper tests exercise both entry points (`mapAgentConnectionEvent` and the legacy `mapAgentSessionEvent`) under `web/server/src/__tests__/`.

## Key source files

| File | Purpose |
| --- | --- |
| `web/server/src/event-mapper.ts` | The entire translation layer: connection/session/core mappers, hydration, question normalization, error envelopes. |
| `web/server/src/prime-agent-presentation.ts` | Presentation container helpers (`upsertArtifact`, `stablePresentationId`) the mapper uses. |
| `web/protocol/src/chat-protocol.ts` | The `ChatStreamEvent` union and frame types this file produces. |
| `web/server/src/wrap-api-handler.ts` | The transport-level `NETWORK_DISCONNECTED` envelope complementing the mapper's stream envelopes. |
