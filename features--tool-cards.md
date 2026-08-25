# Tool cards

Active contributors: Zachary BENSALEM

Every tool call the engine makes becomes a typed `tool-*` part on an assistant
message. The part type is derived server-side by
`web/server/src/event-mapper.ts` (`makeToolType`): split the tool name on
`_`/`-`/spaces, PascalCase it, special-case `ipython` -> `IPython`, and
uppercase short lowercase words (`mcp` -> `MCP`). The browser then dispatches
on that string.

## Part-type dispatch

The entry point is `ToolRenderer`
(`web/design/src/components/agents/tools/tool-renderer.tsx`). In the Fleet
shell it is wrapped by `FleetPiToolRenderer`
(`web/design/src/components/fleet-pi/chat/fleet-pi-tool-renderer.tsx`), which
first hides `tool-Thinking`/`tool-FleetReasoning` parts and completed
Bash/IPython cards (those live in the Artifacts panel instead, see
`isCompletedArtifactTool`), then tries the BEUI presentation layer before
falling back to `ToolRenderer`.

Dispatch order inside `ToolRenderer`:

1. **Specialized switches**: `tool-Bash` -> `BashTool`, `tool-IPython` ->
   `IpythonTool`, `tool-Edit`/`tool-Write` -> `EditTool`,
   `tool-WebSearch`/`tool-Grep`/`tool-Glob` -> `SearchTool`,
   `tool-PlanWrite` -> `PlanTool`, `tool-TodoWrite` -> `TodoTool`,
   `tool-Question` -> `QuestionTool`, `tool-Task`/`tool-Agent` -> a
   collapsed `ToolGroup` ("Task completed" / "Running task"),
   `tool-Thinking` -> `ThinkingTool`.
2. **MCP tools**: `parseMcpToolType` recognizes `tool-mcp__<server>__<tool>`
   (and built-in resource tools like `tool-ReadMcpResource`) and renders
   `McpTool`, or a custom renderer from `PI_TOOL_RENDERERS`
   (`web/design/src/components/fleet-pi/pi/tool-renderers.tsx`, currently an
   empty table kept for type-compat).
3. **Registry lookup**: `tool-Read`, `tool-Edit`, `tool-Grep`, and other
   entries in `tool-registry.ts` render as `GenericTool` rows with computed
   titles/subtitles.
4. **Fallback**: any unknown `tool-*` degrades to a `GenericTool` row named
   after the tool.

## Per-tool renderers

| Part type | Component (`web/design/src/components/agents/...`) | Notes |
| --- | --- | --- |
| `tool-IPython` | `tools/ipython-tool.tsx` | Cell card with code, stdout/stderr/result details, error traceback, "kernel restarted" badge; `%%bash` cells labeled shell. |
| `tool-Bash` | `tools/bash-tool.tsx` | Command + streaming output; approval footer when the part carries one. |
| `tool-Edit` / `tool-Write` | `tools/edit-tool.tsx` | Diff view built from `old_content`/`content` in output (falling back to input strings) via `MultiFileDiff`. |
| `tool-Thinking` | `tools/thinking-tool.tsx` | Collapsible "Thinking/Thought" row; Fleet additionally suppresses it entirely. |
| `tool-TodoWrite` | `tools/todo-tool.tsx` | Old/new todo lists with status icons. |
| `tool-PlanWrite` | `tools/plan-tool.tsx` | Plan file card with approval state (`awaiting_approval`, approved, completed). Fleet also synthesizes these cards client-side for plan mode — see below. |
| `tool-Task` / `tool-Agent` | `tools/tool-group.tsx` | Nested subagent activity collapsed into one group row with counts. |
| `tool-Question` | `question/question-tool.tsx` | Interactive dialog card; also drives the composer's question bar. |
| `tool-WebSearch` / `tool-Grep` / `tool-Glob` | `tools/search-tool.tsx` | Query/pattern subtitle plus parsed result/citation list. |
| MCP `tool-mcp__server__tool` | `tools/mcp-tool.tsx` | Server/tool name header, unwrapped text output (`unwrapMcpOutput`). |

## State lifecycle

Each part carries `state: "input-streaming" | "output-available" |
"output-error"`. One call maps to up to three `tool` frames sharing a
`toolCallId`: start (args only), updates (partial results merged into the
same part by both the mapper's `upsertCurrentToolPart` and the browser's
`upsertAssistantToolPart`), and end with the terminal state. Transcript
hydration (`toChatMessagesFromAgentMessages`) produces only terminal states,
so cards look identical live and replayed.

```mermaid
stateDiagram-v2
    [*] --> input_streaming: tool_execution_start
    input_streaming --> input_streaming: update (partial result)
    input_streaming --> output_available: end (ok)
    input_streaming --> output_error: end (isError)
    output_available --> [*]
    output_error --> [*]
```

## Question dialogs via pending dialogs

Engine extension dialogs (`confirm`, `select`, `input`) are answered through
`WebUIContext` in `web/server/src/prime-bridge.ts`. Each open registers an
entry in the `PendingDialogRegistry`
(`web/server/src/pending-dialogs.ts`) and emits a `tool-Question` part with
`state: "input-streaming"` whose input is `{kind: "select"|"confirm"|"text",
title, options?, placeholder?}`. Entries survive tab reloads: new SSE clients
replay still-pending question frames (see
[streaming chat](features--streaming-chat)), and any tab answers via
`POST /api/chat/question`, which resolves the registry promise the engine
awaits. Dialogs time out after 60 s (auto-cancel emits
`state: "output-error"` so UIs clear the card); abort cancels all of them
with reason `user-abort`.

On the client, `web/app/src/lib/pi/question-pending.ts`
(`isQuestionToolPartPending`) decides which card is unanswered, and
`use-pending-question-bar.ts` lifts the newest pending question into the
composer bar (`QuestionPrompt`). Submitting posts
`{sessionId, toolCallId, answer}` where the answer kind is `single`, `multi`,
`text`, or `skip`.

Plan mode reuses the same card machinery: when a plan-mode turn ends,
`use-pi-chat-messaging.ts` parses todo steps out of the final text
(`plan-state.ts`, `plan-parser.ts`) and inserts a synthetic `tool-PlanWrite`
part with a pending decision bound to `plan-mode-decision-<id>`; choosing
execute/refine sends a follow-up message with the matching `planAction`.
These decisions are persisted as plan presentation records via
`PUT /api/chat/session`.

Related pages: [ChatStreamEvent](primitives--chat-stream-event) for
frame semantics, [streaming-chat](features--streaming-chat) for delivery,
[AgentMessage](primitives--agent-message) for transcript shapes, and
[coding-agent tools](packages--coding-agent--tools) for the engine-side
tool implementations behind these cards.
