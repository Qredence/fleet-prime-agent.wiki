# Tool cards

**Active contributors:** Zachary BENSALEM

## Purpose

Tool cards are how a running agent's tool calls appear in the chat transcript: collapsible rows that stream arguments, show live output, and resolve to a final status. This page covers the component family in `web/design/src/components/product/fleet-pi/chat/` and the beui card primitives they compose from `web/design/src/components/registry/beui/agents/`. The feature-level behavior (which tools exist, what the server sends) is described in [tool cards feature](features--tool-cards); this page is about the rendering machinery.

## Key abstractions

- `FleetPiToolRenderer` (`web/design/src/components/product/fleet-pi/chat/fleet-pi-tool-renderer.tsx`) — the single entry point wired into the chat; routes every `tool-*` message part through the BEUI presentation layer with a fallback to the specialized dispatchers.
- `BeuiToolRenderer` (`web/design/src/components/product/fleet-pi/chat/beui-tool-renderer.tsx`) — renders a normalized tool part as a card: `ToolResult`, `TodoList`, `FleetAgentPlan`, `Citations`, `ImageGeneration`, or `FileDiff`.
- `normalizeFleetToolPart` (`web/design/src/components/product/fleet-pi/chat/beui-tool-normalizer.ts`) — turns a raw chat-protocol tool part into a `NormalizedFleetToolPart` (name, status, input, output summary, metadata, approval, and a `FleetToolDetail`).
- `ToolResult` / `ToolResultOutput` (`web/design/src/components/registry/beui/agents/tool-result.tsx`) — the collapsible card shell with `ToolResultStatus` (`running | success | error | cancelled`), copy/retry actions, and an auto-scrolling log viewport.
- `ToolRenderer` (`web/design/src/components/registry/beui/agents/tools/tool-renderer.tsx`) — the fallback dispatcher with per-tool components: `BashTool`, `IpythonTool`, `EditTool`, `SearchTool`, `PlanTool`, `TodoTool`, `QuestionTool`, `ToolGroup` (for `tool-Task`/`tool-Agent`), `ThinkingTool`, `McpTool`, and `GenericTool`.
- `PI_TOOL_RENDERERS` (`web/design/src/components/product/fleet-pi/pi/tool-renderers.tsx`) — the empty custom-renderer table kept for the chat shell's wiring; prime-agent's native tool surface (ipython/edit/bash) is owned by the specialized components instead.
- `getToolStatus` / `toolRegistry` (`web/design/src/components/registry/beui/agents/tools/tool-registry.ts`, `utils/format-tool.ts`) — registry metadata and pending/error derivation for generic tools.

## How it works

A `ChatMessage` part with `type: "tool-<Name>"` carries `state` (`input-streaming`, `output-available`, `output-error`, `cancelled`…), `input`/`args`, `output`/`result`, and `toolCallId`. `FleetPiAgentChat` (`web/design/src/components/product/fleet-pi/chat/fleet-pi-agent-chat.tsx`) filters out reasoning parts, normalizes tool parts, and builds elements via `buildAssistantElements` (`web/design/src/components/registry/beui/agents/message-turns.tsx`) with `FleetPiToolRenderer` as the tool renderer and `FleetGenerativeTextRenderer` for text. `FleetPiToolRenderer` itself is a lazy chunk (a deliberate bundle boundary) and returns `null` for `tool-Thinking`/`tool-FleetReasoning`.

`normalizeFleetToolPart` is tolerant by design: `input` may arrive under `input` or `args` (as object or JSON string), output under `output` or `result`, and the output summary recognizes stdout/stderr aliases (`standardOutput`, `standard_error`), error aliases (`errorMessage`, `evalue`), duration (`durationMs`/`duration`), and `kernelRestarted`. Status derivation maps part state plus the chat status onto the card status: streaming input counts as `running` only while the chat is streaming, otherwise `cancelled`; `output-available`/`complete`/`success` map to `success`; `output-error`, an `error` field, or `cancelled`/`aborted` map to `error`/`cancelled`.

From the summary the normalizer picks a detail kind, checked in this order:

1. `todo` — when the tool name contains `todo` or `plan` and plan items exist (status mapped `in_progress` → `in-progress`, etc.).
2. `citations` — names containing `search`, `web`, `source`, or `citation`, with URLs validated through `isSafeExternalUrl`.
3. `image` — names containing `image` or `generat` with a URL in the output.
4. `diff` — names containing `edit`, `write`, or `patch` with a unified diff/patch; lines parsed by `parseDiffLines` into added/removed/context.
5. `output` — the default: labeled sections (`stdout`, `stderr`, `result`, `error`, `output`), an optional source block from the input's `command`/`cmd`/`code`/`script` (language inferred: `bash`/`shell` → bash, `python` → python with `%%bash` detection, JSON when structured), and metadata such as duration or kernel restarts.

`BeuiToolRenderer` maps each detail kind to its card: `TodoList` for plans (or the animated `FleetAgentPlan` presentation when a `PlanWrite` call is executing — and it deliberately keeps the fallback `PlanTool` renderer when `pendingDecision` is set so the Execute/Stay/Refine controls survive), `Citations`, `ImageGeneration`, `FileDiff`, and otherwise `ToolResult` with `ToolResultOutput` sections, a `CodeBlock` source block (status `streaming` while running), and a `ToolApproval` footer when the part carries an approval record ("Fleet Prime permission"). The `question` tool is always delegated to the fallback so its interactive UI stays intact.

```mermaid
graph TD
    P["ChatMessage part<br/>type tool-Name"] --> FPR["FleetPiToolRenderer<br/>lazy chunk"]
    FPR -->|"tool-Thinking / tool-FleetReasoning"| N["null"]
    FPR -->|"tool-*"| BTR["BeuiToolRenderer"]
    BTR --> NRM["normalizeFleetToolPart<br/>beui-tool-normalizer.ts"]
    NRM -->|"detail todo"| TL["TodoList / FleetAgentPlan"]
    NRM -->|"detail citations"| CIT["Citations"]
    NRM -->|"detail image"| IMG["ImageGeneration"]
    NRM -->|"detail diff"| FD["FileDiff"]
    NRM -->|"detail output"| TR["ToolResult + ToolResultOutput<br/>+ CodeBlock + ToolApproval"]
    BTR -->|"no detail / question /<br/>planwrite pendingDecision"| FB["ToolRenderer fallback<br/>tools/tool-renderer.tsx"]
    FB --> BT["BashTool · IpythonTool · EditTool<br/>SearchTool · PlanTool · TodoTool<br/>QuestionTool · ToolGroup · McpTool"]
    FB --> GT["GenericTool<br/>tool-registry + name fallback"]
```

The `ToolResult` shell owns the streaming UX: it auto-opens when a new run starts, collapses on completion when `collapseOnComplete` is set (Fleet passes `false` to keep cards open), auto-scrolls the log viewport to the bottom on every frame while `running`, exposes copy (from `copyText`) and retry actions, announces state via `aria-busy` and a `role="log"` viewport, and animates title/meta/status swaps with `ActionSwapRollText`.

## Integration points

- [Tool cards feature](features--tool-cards) — the tool set and server-side behavior behind these cards.
- [Streaming chat](features--streaming-chat) — how tool parts arrive as mapped SSE events in `ChatMessage.parts`.
- [Chat state](packages--web-app--chat-state) — the app-level state that feeds `chatStatus` into the renderers.
- [Web design system](packages--web-design) — the `ui/` primitives and registry provenance these cards build on.
- [OpenUI artifacts](features--openui-artifacts) — text parts are rendered by `FleetGenerativeTextRenderer`, which may emit generative UI instead of markdown.
- [Managed kernels](features--managed-kernels) — IPython cards (source label "IPython", `%%bash` detection) surface managed-kernel runs, including the `kernel restarted` metadata.

## Entry points for modification

- Changing how a specific tool renders as a card: adjust the detail-kind heuristics in `web/design/src/components/product/fleet-pi/chat/beui-tool-normalizer.ts` (name matching and output summary) — no component changes needed for pure display tweaks.
- Adding a bespoke card for a named tool: add a component under `web/design/src/components/registry/beui/agents/tools/` and a `case` in `web/design/src/components/registry/beui/agents/tools/tool-renderer.tsx`, or register a custom renderer in a `toolRenderers` table (matched for MCP tools by parsed name and for plain `tool-*` parts by suffix).
- Card shell behavior (collapse, copy, retry, aria): edit `web/design/src/components/registry/beui/agents/tool-result.tsx`; it is vendored beui code, so record changes in `web/design/component-sources.json`.
- Plan/decision behavior: the `PlanWrite` special cases live in `web/design/src/components/product/fleet-pi/chat/beui-tool-renderer.tsx` — keep the `pendingDecision` fallback intact when touching it.

## Key source files

| File | Purpose |
| --- | --- |
| `web/design/src/components/product/fleet-pi/chat/fleet-pi-tool-renderer.tsx` | Entry renderer: BEUI first, reasoning parts suppressed, fallback wiring. |
| `web/design/src/components/product/fleet-pi/chat/beui-tool-normalizer.ts` | Part → `NormalizedFleetToolPart`: status, output summary, detail kinds, diff/citation/todo parsing. |
| `web/design/src/components/product/fleet-pi/chat/beui-tool-renderer.tsx` | Detail-kind → card mapping and the `PlanWrite` decision guard. |
| `web/design/src/components/registry/beui/agents/tool-result.tsx` | Collapsible card shell: statuses, disclosure, copy/retry, auto-scroll, swap animations. |
| `web/design/src/components/registry/beui/agents/tools/tool-renderer.tsx` | Fallback dispatcher for specialized tools, MCP tools, custom tables, and generic tools. |
| `web/design/src/components/registry/beui/agents/tools/tool-registry.ts` | Registry metadata (`title`/`subtitle`) for known generic tools. |
| `web/design/src/components/product/fleet-pi/pi/tool-renderers.tsx` | Empty `PI_TOOL_RENDERERS` table kept for the chat shell contract. |
| `web/design/src/components/product/fleet-pi/chat/fleet-pi-agent-chat.tsx` | Composes turns, activity items, and element building around the tool renderer. |
