# Tool cards

Active contributors: Zachary BENSALEM

## Purpose

Tool calls arrive in assistant messages as parts typed `tool-<Name>`. This page covers the registry and dispatch machinery that turns those parts into cards: the two-layer dispatch in `web/design` (payload-first BEUI normalizer, then the specialized/registry fallback), the metadata registry for one-line cards, MCP tool parsing, and the nested sub-agent grouping. User-facing behavior of individual cards (what expands, what shows elapsed time, copy actions) is covered in [tool cards UX](features--tool-cards); this page is about how a part gets routed.

## Directory layout

```
src/components/agents/tools/
  tool-registry.ts       toolRegistry metadata + parseMcpToolType
  tool-renderer.tsx      ToolRenderer: specialized switch -> MCP -> custom -> registry -> fallback
  generic-tool.tsx       one-line icon/title/subtitle row (used by registry entries)
  tool-group.tsx         collapsible group card for Task/Agent with nested children
  tool-row-base.tsx      shared row layout for nested tool lists
  bash-tool.tsx          command + output card
  edit-tool.tsx          edit/write card with @pierre/diffs rendering
  ipython-tool.tsx       cell + kernel output card
  plan-tool.tsx          plan card (approval-aware)
  todo-tool.tsx          todo list card
  search-tool.tsx        shared card for WebSearch/Grep/Glob
  thinking-tool.tsx      reasoning card
  mcp-tool.tsx           MCP server tool card + unwrapMcpOutput
  tool-approval-footer.tsx  inline approve/reject footer
src/components/fleet-pi/chat/
  fleet-pi-tool-renderer.tsx  dispatch entry point used by the Fleet chat
  beui-tool-normalizer.ts     normalizeFleetToolPart: raw part -> NormalizedFleetToolPart
  beui-tool-renderer.tsx      BeuiToolRenderer: payload-first cards with fallback
```

## How it works

### The dispatch chain

`buildAssistantElements` in `message-turns.tsx` emits one `<ToolRendererComponent>` per tool part (after grouping nested sub-agent children; see below). The Fleet chat passes `FleetPiToolRenderer`, which runs a two-stage dispatch:

1. `tool-Thinking` and `tool-FleetReasoning` parts render nothing here; the Fleet chat extracts reasoning separately into `FleetReasoningPanel`.
2. Every other `tool-*` part first goes to `BeuiToolRenderer` with the legacy `ToolRenderer` pre-rendered as its `fallback` prop.
3. `BeuiToolRenderer` calls `normalizeFleetToolPart(part, chatStatus)`. If normalization yields a `detail` payload, it renders a rich card; otherwise it returns the fallback.

```mermaid
graph TD
    A[tool part] --> B{FleetPiToolRenderer}
    B -->|tool-Thinking / FleetReasoning| Skip[render nothing]
    B -->|any other tool-*| C[BeuiToolRenderer]
    C -->|normalizer yields detail| D[rich card: ToolResult / TodoList / FileDiff / Citations / ImageGeneration / FleetAgentPlan]
    C -->|no detail| E[ToolRenderer fallback]
    E -->|Bash IPython Edit Write WebSearch Grep Glob PlanWrite TodoWrite Question Task Agent Thinking| F[specialized components]
    E -->|mcp prefix or builtin MCP names| G[McpTool or custom renderer]
    E -->|registered partType| H[GenericTool from toolRegistry]
    E -->|unknown| I[GenericTool with raw tool name]
```

The fallback stage is the classic `agents/tools/tool-renderer.tsx` switch:

- Specialized components: `tool-Bash` → `BashTool`, `tool-IPython` → `IpythonTool`, `tool-Edit`/`tool-Write` → `EditTool`, `tool-WebSearch`/`tool-Grep`/`tool-Glob` → `SearchTool`, `tool-PlanWrite` → `PlanTool`, `tool-TodoWrite` → `TodoTool`, `tool-Question` → `QuestionTool`, `tool-Task`/`tool-Agent` → `ToolGroup`.
- MCP: `parseMcpToolType` recognizes the `tool-mcp__<server>__<name>` prefix and four builtin names (`ListMcpResources`, `ReadMcpResource` and their `*Tool` aliases). If the host passed a `toolRenderers` map with a matching name, that custom renderer wins; otherwise `McpTool` renders a generic MCP card. `unwrapMcpOutput` unwraps the MCP content envelope before display.
- Custom renderers for plain `tool-*` names: the `toolRenderers` record (typed `Record<string, ComponentType<CustomToolRendererProps>>`) is consulted for non-MCP parts too. In the current Fleet wiring `PI_TOOL_RENDERERS` is an empty table kept for type compatibility; host-provided renderers plug in through `FleetPiAgentChat`'s `toolRenderers` prop.
- Registry: `toolRegistry[partType]` supplies `icon`, `title(part)`, `subtitle(part)`, and `variant` ("simple" or "collapsible"); `GenericTool` renders the one-line row with pending/error state from `getToolStatus(part, chatStatus)`.
- Final fallback: strip the `tool-` prefix and show "Running <name>" or "<name>".

Custom renderers receive a normalized `status` derived by `deriveToolStatus`: `input-streaming` → `streaming`, `output-available` → `success`, `output-error` → `error`, otherwise pending-ness from the chat status.

### The BEUI normalizer

`normalizeFleetToolPart` in `beui-tool-normalizer.ts` is a payload-first projection. It tolerates the shape variance the wire protocol actually produces: `input` or `args` (objects or JSON strings), `output` or `result`, plus an optional nested `details` record. Steps:

- `summarizeOutput` flattens `output.details` into the output record and extracts `stdout`/`stderr` (with snake/camel aliases), `error`, `durationMs`, `kernelRestarted`, and whether the payload is structured.
- `resultStatus` maps part state to `ToolResultStatus` (`running`, `success`, `error`, `cancelled`), using the chat status to decide whether an unfinished part is still running or was interrupted.
- A `detail` is then chosen by kind, in priority order:
  1. `todo` — tool name contains "todo"/"plan" and items were found (input `todos`, or `plan.todos/items`, or output variants).
  2. `citations` — search-like names with `results`/`sources`/`citations` arrays; unsafe URLs are dropped via `isSafeExternalUrl`.
  3. `image` — image/generation-like names with a `url` in the output.
  4. `diff` — edit/write/patch-like names with a `diff`/`patch` string; `parseDiffLines` splits it into added/removed/context rows.
  5. `output` — anything with a command, non-empty output content, an approval record, or metadata; sections are laid out as labeled `stdout`/`stderr`/`result`/`error` blocks with a language guess (`bash`, `python`, `json`, `text`).
- Parts without any of these (for example a plain `tool-Read` row) return no `detail`, so the fallback chain renders the registry one-liner.

`BeuiToolRenderer` maps kinds to presentational components: `TodoList`, `Citations`, `ImageGeneration`, `FileDiff`, and `ToolResult` with `ToolResultOutput` sections and an inline `ToolApproval` when the payload carries an `approval` record. Two carve-outs: `tool-Question` always falls back to the specialized question card, and `tool-PlanWrite` with a `pendingDecision` keeps the fallback `PlanTool` because that renderer owns the Execute/Stay/Refine controls. `tool-PlanWrite` in executing state renders `FleetAgentPlan` instead.

### The metadata registry

`toolRegistry` in `tool-registry.ts` is a `Record<string, ToolMeta>` of roughly twenty entries covering the engine's built-in tools: `Task`/`Agent`, `Skill`, `Grep`, `Glob`, `Read`, `Edit`, `Write`, `Bash`, `IPython`, `WebFetch`, `WebSearch`, `TodoWrite`, `PlanWrite`, `ExitPlanMode`, `NotebookEdit`, `BashOutput`, `KillShell`, `cloning`, `Thinking`. Each entry computes a title and subtitle from the part; pending vs done phrasing comes from checking `part.state` against `output-available`/`output-error`. `getDisplayPath` strips sandbox prefixes (via `lib/workspace-path-nav.ts`) and truncates absolute paths at known root indicators (`apps`, `packages`, `src`, …) so subtitles stay short.

### Nested sub-agent grouping

`buildAssistantElements` (in `agents/message-turns.tsx`) pre-groups before dispatch:

- Collects all `tool-Task`/`tool-Agent` parts with a string `toolCallId`.
- Any other tool part whose `toolCallId` matches `parent:child` where `parent` is a collected Task/Agent id is attached to that parent's `nestedTools` list and skipped as a top-level element.
- `tool-TaskOutput` parts are dropped entirely (their content is folded into the group).

`ToolGroup` renders the parent card. While pending it auto-expands after 60ms, reveals nested rows one per 450ms with a running count summary (files/searches/commands), and collapses on completion. `summarizeNestedTools` produces the completion subtitle, and elapsed time comes from `callProviderMetadata.custom.startedAt` or `part.startedAt`.

### Element identity

React keys for tool elements come from `getAssistantToolElementKey`:

- A non-empty `toolCallId` is authoritative: key is `tool-call:<id>`.
- Unkeyed fragments get `unkeyed-tool:<messageId>:<type>:<occurrence>`, a disjoint namespace. This assumes the protocol only appends fragments; reordering unkeyed fragments is unsupported.

`scripts/message-turn-identity-check.tsx` asserts these rules (plus unique keys across a synthetic mixed part list) and runs in `npm run check:rendering`. See [tooling](how-to-contribute--tooling).

## Key abstractions

| Abstraction | File | Notes |
| --- | --- | --- |
| `ToolMeta` | `agents/tools/tool-registry.ts` | icon + title/subtitle functions + variant, keyed by part type |
| `parseMcpToolType` | `agents/tools/tool-registry.ts` | `tool-mcp__server__name` prefix parsing + builtin MCP table |
| `ToolRenderer` | `agents/tools/tool-renderer.tsx` | memoized fallback dispatch; takes optional `toolRenderers` overrides |
| `NormalizedFleetToolPart` / `FleetToolDetail` | `fleet-pi/chat/beui-tool-normalizer.ts` | payload-first projection; detail kinds: output, diff, todo, citations, image |
| `FleetPiToolRenderer` | `fleet-pi/chat/fleet-pi-tool-renderer.tsx` | dispatch entry point for the Fleet chat |
| `ToolGroup` | `agents/tools/tool-group.tsx` | nested sub-agent card with streaming reveal |
| `CustomToolRendererProps` | `agents/types.ts` | host override contract: name, input, output, status |

## Integration points

- `buildAssistantElements` in `agents/message-turns.tsx` decides keying, grouping, and suppression; dispatchers only see one part at a time.
- `getToolStatus` in `agents/utils/format-tool.ts` interprets part `state` against the chat status; both dispatch layers use it.
- `normalizeAssistantToolParts` in `agents/utils/tool-part-normalizer.ts` parses stringified JSON in `input`/`output`/`result` before any renderer sees the parts.
- The app layer can inject custom renderers through `FleetPiAgentChat`'s `toolRenderers` prop (currently `PI_TOOL_RENDERERS`, an empty table kept for wiring compatibility).
- Event mapping on the server decides which part types exist at all; see [architecture](overview--architecture) and the adapter contract in `web/docs/architecture/fleet-adapter-contract-v1.md`.

## Entry points for modification

- **Add a one-line card for a new engine tool**: add a `toolRegistry` entry in `web/design/src/components/agents/tools/tool-registry.ts`. No renderer code needed unless the card should expand.
- **Add a specialized rich card**: create a component in `agents/tools/`, add a case to the switch in `tool-renderer.tsx`.
- **Make the BEUI layer handle a new payload shape**: extend the kind detection in `normalizeFleetToolPart` (new `FleetToolDetail` kinds require a matching branch in `beui-tool-renderer.tsx`).
- **Add a host-specific renderer**: register it in `PI_TOOL_RENDERERS` or pass it through `toolRenderers`; the renderer receives pre-derived `status`.
- **Change grouping behavior**: `buildAssistantElements` (grouping/suppression) and `ToolGroup` (reveal timing, summaries).
- After touching `message-turns.tsx` keying, run `pnpm --dir web --filter @prime-agent/web-design run check:message-identities`.

## Key source files

| File | Role |
| --- | --- |
| `web/design/src/components/agents/tools/tool-registry.ts` | metadata registry, MCP parsing |
| `web/design/src/components/agents/tools/tool-renderer.tsx` | fallback dispatch switch |
| `web/design/src/components/agents/tools/tool-group.tsx` | nested sub-agent group card |
| `web/design/src/components/fleet-pi/chat/fleet-pi-tool-renderer.tsx` | Fleet dispatch entry point |
| `web/design/src/components/fleet-pi/chat/beui-tool-normalizer.ts` | payload normalization |
| `web/design/src/components/fleet-pi/chat/beui-tool-renderer.tsx` | rich card mapping |
| `web/design/src/components/agents/message-turns.tsx` | grouping + element keys |
| `web/design/src/components/agents/utils/tool-part-normalizer.ts` | JSON-string part normalization |
| `web/design/scripts/message-turn-identity-check.tsx` | key identity contract check |

## Related

- [Web design](packages--web-design) — package overview
- [Tool cards UX](features--tool-cards) — user-facing card behavior
- [Panels and settings](packages--web-design--panels-settings) — where tool outputs surface in the workspace/artifacts panels
- [Tooling](how-to-contribute--tooling) — contract checks in CI
