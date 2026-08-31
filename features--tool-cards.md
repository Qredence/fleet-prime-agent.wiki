# Tool cards

**Active contributors:** Zachary BENSALEM

## User story

When the agent runs a command, edits a file, or searches the web, you do not see raw JSON — you see a card appear under the assistant's reply with a friendly title ("Running command", "Reading", "Created plan") and a live-shimmering state. Arguments stream in while the tool runs, then the card resolves to success or error with its output: stdout/stderr sections for shell work, a colorized diff for edits, a checkbox list for plans, source links for web searches. Card results that represent durable outputs (bash runs, RLM children, compactions, OpenUI pages) get an "Open in Artifacts" action that jumps to the Artifacts panel.

## How it works

**Server: parts from engine events.** The [event mapper](packages--web-server--event-mapper) converts engine `tool_execution_start` / `tool_execution_update` / `tool_execution_end` events into `tool` frames carrying a `ChatToolPart`. The part type is `tool-` plus a PascalCase tool name (`makeToolType`, with `ipython` special-cased to `tool-IPython` and short acronyms uppercased), `categorizeTool` assigns one of the `ChatToolCategory` values — `kernel`, `system`, `question`, `plan`, `rlm`, `mcp`, `custom` — and the lifecycle is carried in `state`: `input-streaming` while args/preview stream, then `output-available` or `output-error` at `tool_execution_end`, where the error path also attaches a typed `FleetErrorEnvelope` and a `durationMs`. IPython sent-agent messages re-emit the `tool-IPython` part with accumulated subagent messages, and extension dialogs surface as `tool-Question` parts.

**Client: reducer upserts.** `applyChatStreamEvent` routes `tool` frames through `upsertAssistantToolPart` (`web/app/src/lib/pi/chat-message-helpers.ts`), which matches existing parts by `type` + `toolCallId` and merges the new state in place — so a card opened at `input-streaming` is the same React element that later shows output. New parts are inserted before the message's text block. On `done`, the terminal message replaces the in-flight bubble, preserving streamed tool parts (`carryForwardReasoningPresentation` also keeps reasoning parts).

**Design pipeline.** Rendering flows through `web/design`: `ConversationTurnView` groups messages into turns, `AssistantMessage` builds elements via `buildAssistantElements` over `normalizeAssistantToolParts(...)` parts, and every `tool-` part is handed to `FleetPiToolRenderer` (lazy-loaded). `FleetPiToolRenderer` hides `tool-Thinking` / `tool-FleetReasoning` and gives every other tool part to `BeuiToolRenderer` first, with the legacy `ToolRenderer` (plus the `PI_TOOL_RENDERERS` table, currently empty) as fallback so unknown tools degrade safely.

`BeuiToolRenderer` calls `normalizeFleetToolPart(part, chatStatus)` (`web/design/src/components/product/fleet-pi/chat/beui-tool-normalizer.ts`), which flattens `input`/`args` and `output`/`result` into a summary — `stdout`, `stderr`, `result`, `error`, `durationMs`, `kernelRestarted` — derives display status (`state: input-streaming` plus a streaming chat means "running"; an aborted stream leaves the card "cancelled"), and picks a detail kind:

- `todo` — parsed from `todos`/`plan.todos` fields; renders `TodoList`, or `FleetAgentPlan` for an executing plan. A `tool-PlanWrite` part awaiting its Execute/Stay/Refine decision (`input.pendingDecision`) is deliberately left to the fallback `PlanTool`, which owns those controls.
- `citations` — from search/web/source tool outputs with `results`/`sources` arrays; URLs pass `isSafeExternalUrl`; renders `Citations`.
- `image` — generated-image URL outputs; renders `ImageGeneration`.
- `diff` — `diff`/`patch` fields on edit/write tools, parsed by `parseDiffLines` into `FileDiff` lines.
- `output` — everything else: a `ToolResult` card with `ToolResultOutput` sections (stdout / stderr / result / error), an optional `CodeBlock` source view for `command`/`code` inputs (bash vs IPython language heuristics), a `ToolApproval` block when the part carries a permission decision, and metadata chips like `1234ms` or `kernel restarted`.

**Fallback family.** When the normalizer has no rich detail (or the part is a question), the legacy `ToolRenderer` dispatches by part type: `BashTool`, `IpythonTool`, `EditTool` (Edit/Write), `SearchTool` (WebSearch/Grep/Glob), `PlanTool`, `TodoTool`, `QuestionTool`, `ThinkingTool`, `ToolGroup` for nested `tool-Task`/`tool-Agent` subagent runs, MCP parts via `parseMcpToolType` (+ optional custom renderers), and `toolRegistry` metadata (`web/design/src/components/registry/beui/agents/tools/tool-registry.ts`) supplying icons, pending/complete titles, and subtitles for everything else, ending in `GenericTool`.

**Artifacts linkage.** Independently of the card body, `buildActivityItems` in `fleet-pi-agent-chat.tsx` turns tool parts into activity rows and, when a [session presentation](features--session-presentation) artifact has a matching `sourceToolCallId`, attaches an "Open in Artifacts" action that selects that artifact in the Artifacts panel.

```mermaid
graph TD
    E["engine tool_execution_*"] --> MAP["event mapper tool frames<br/>state: input-streaming / output-available / output-error"]
    MAP --> POST["NDJSON turn stream + SSE replay"]
    POST --> RED["applyChatStreamEvent<br/>upsertAssistantToolPart by toolCallId"]
    RED --> TURN["ConversationTurnView / AssistantMessage"]
    TURN --> FPR["FleetPiToolRenderer"]
    FPR -->|"tool-Thinking / tool-FleetReasoning"| HIDE["hidden"]
    FPR -->|"every other tool-*"| BEUI["BeuiToolRenderer + normalizeFleetToolPart"]
    BEUI -->|"todo / citations / image / diff / output"| RICH["TodoList · Citations · ImageGeneration · FileDiff · ToolResult"]
    BEUI -->|"no detail, question, pending plan decision"| FB["ToolRenderer fallback<br/>BashTool · IpythonTool · EditTool · PlanTool · ToolGroup · GenericTool"]
    RICH --> ART["Open in Artifacts via presentation artifactRuns"]
```

## Key modules

| Module | What it does |
| --- | --- |
| `web/server/src/event-mapper.ts` | Builds `ChatToolPart` frames from engine tool events: naming (`toPascalCase`), categorization (`categorizeTool`), lifecycle states, error envelopes, durations. |
| `web/protocol/src/chat-types.ts` | `ChatToolPart` and `ChatToolCategory` — the part contract every renderer consumes. |
| `web/protocol/src/chat-protocol.ts` | The `tool` frame in the `ChatStreamEvent` union. |
| `web/app/src/lib/pi/chat-message-helpers.ts` | `upsertAssistantToolPart` — merges streaming updates into the assistant message by type + `toolCallId`. |
| `web/app/src/lib/pi/chat-stream-state.ts` | Reducer wiring for `tool` frames, including assistant-id reconciliation for parts that arrive before the bubble id is known. |
| `web/design/src/components/product/fleet-pi/chat/fleet-pi-agent-chat.tsx` | Turn grouping, element building, activity items, and artifact open-actions around the cards. |
| `web/design/src/components/product/fleet-pi/chat/fleet-pi-tool-renderer.tsx` | Entry renderer: hides reasoning parts, routes to BEUI first with the legacy renderer as fallback. |
| `web/design/src/components/product/fleet-pi/chat/beui-tool-normalizer.ts` | `normalizeFleetToolPart` — input/output summarization, status derivation, detail-kind detection (todo/citations/image/diff/output), diff parsing. |
| `web/design/src/components/product/fleet-pi/chat/beui-tool-renderer.tsx` | BEUI presentation layer mapping normalized details to `TodoList`, `Citations`, `ImageGeneration`, `FileDiff`, `ToolResult`, `ToolApproval`, `FleetAgentPlan`. |
| `web/design/src/components/registry/beui/agents/tools/tool-renderer.tsx` | Legacy dispatcher: specialized tools, MCP parsing, registry metadata, generic fallback. |
| `web/design/src/components/registry/beui/agents/tools/tool-registry.ts` | Per-tool icons, pending/complete titles, subtitles, and diff-stat subtitles for the registry-rendered tools. |

## Configuration and extension points

- Adding a specialized card: give the part a `tool-<Name>` type on the server (`makeToolType`), then either add a BEUI detail path in `beui-tool-normalizer.ts` (preferred — output-shaped detection usually needs no new code) or a case in the legacy `ToolRenderer` switch with a `ToolMeta` entry in `tool-registry.ts`.
- Per-tool custom renderers: `PI_TOOL_RENDERERS` in `web/design/src/components/product/fleet-pi/pi/tool-renderers.tsx` maps tool names to `CustomToolRendererProps` components consumed by the fallback `ToolRenderer` for both MCP and plain `tool-*` parts.
- Status semantics: `resultStatus` in `beui-tool-normalizer.ts` and `deriveToolStatus` in `tool-renderer.tsx` both translate `state` + `chatStatus` — keep them in sync when adding states like `cancelled`.
- Safe-link policy: citation URLs are gated by `isSafeExternalUrl` (`web/design/src/lib/safe-external-url.ts`); image cards only render normalized URLs from tool output.
- The lazy `FleetPiToolRenderer` chunk exists to keep the card pipeline out of the eager bundle (see the bundle contract in [web app](packages--web-app)).

## Integration with the rest of the system

Cards are the visible half of the [chat stream event](primitives--chat-stream-event) contract defined in `web/protocol`; their streaming behavior depends on [streaming chat](features--streaming-chat) delivery and reconciliation. Durable results surface again in the Artifacts panel through [session presentation](features--session-presentation) (`derivePrimeAgentArtifactRuns` merges presentation `artifactRuns` with live tool parts). Plan cards (`tool-PlanWrite`) share state with the [session presentation](features--session-presentation) plan sidecar and its Execute/Refine decision flow. The component family and registry internals are documented in [tool cards design](packages--web-design--tool-cards).
