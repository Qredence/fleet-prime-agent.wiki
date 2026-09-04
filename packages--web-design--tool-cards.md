# Tool cards

Active contributors: Zachary BENSALEM

## Purpose

Fleet tool cards turn protocol tool parts into compact, expandable views for
shell commands, IPython, file operations, search, MCP, plans, questions,
approvals, diffs, citations, and generic tools. The primary normalization
boundary is `web/design/src/components/product/fleet-pi/chat/beui-tool-normalizer.ts`.

## Rendering pipeline

```mermaid
graph LR
    Frame["ChatStreamEvent tool frame"] --> Message["ChatMessage part"]
    Message --> Normalize["normalizeFleetToolPart"]
    Normalize --> Category["tool category and status"]
    Category --> Renderer["FleetPiToolRenderer / BeuiToolRenderer"]
    Renderer --> Card["tool card, diff, approval, question, or artifact"]
```

`normalizeFleetToolPart` accepts the loose `ChatToolPart` projection, extracts
input/output, derives status, parses diff lines and todos, identifies code
language, and builds output sections. `web/design/src/components/product/fleet-pi/chat/beui-tool-renderer.tsx`
maps normalized values to beUI controls. Specialized renderers such as
`web/design/src/components/registry/beui/agents/tools/ipython-tool.tsx` handle
structured output.

`FleetPiAgentChat` groups tool parts into the current conversation turn and
adds activity labels, reasoning summaries, source blocks, and artifact-open
actions. The renderer preserves protocol status distinctions such as running,
available, error, and aborted.

## Tool families

| Family | Source | Presentation |
| --- | --- | --- |
| Bash and file tools | `web/design/src/components/registry/beui/agents/tools/` | Command output, file path, and diff |
| IPython | `web/design/src/components/registry/beui/agents/tools/ipython-tool.tsx` | Code cell with stdout, errors, and rich output |
| Plans and todos | `web/design/src/components/product/fleet-pi/chat/beui-tool-renderer.tsx` | Todo rows and plan decisions |
| Questions and approvals | `web/design/src/components/product/fleet-pi/chat/beui-tool-renderer.tsx` | Answer controls and approval state |
| MCP and custom tools | `web/design/src/components/product/fleet-pi/chat/beui-tool-normalizer.ts` | Generic structured input/output |
| OpenUI | `web/design/src/components/openui/html-artifact.tsx` | Validated embedded document and artifact action |

## Testing

Normalizer tests cover loose input shapes, output summaries, diff parsing,
citations, approvals, and error status. The design package also runs component
contract fixtures and message-turn identity checks. Protocol validation lives
in `web/protocol/src/schemas/chat.ts`.

## Entry points for modification

Add a new display category in the normalizer and keep the generic fallback
usable. Add the specialized visual component under the closest registry
directory and update its contract fixture. If a new tool carries browser-visible
data, extend `web/protocol/src/fleet-contract.ts` and its schemas first.

## Key source files

| File | Purpose |
| --- | --- |
| `web/design/src/components/product/fleet-pi/chat/beui-tool-normalizer.ts` | Loose tool part normalization |
| `web/design/src/components/product/fleet-pi/chat/beui-tool-renderer.tsx` | Normalized tool rendering |
| `web/design/src/components/product/fleet-pi/chat/fleet-pi-agent-chat.tsx` | Turn grouping and activity |
| `web/design/src/components/product/fleet-pi/chat/fleet-pi-tool-renderer.tsx` | Tool renderer selection |
| `web/design/src/components/registry/beui/agents/tools/ipython-tool.tsx` | IPython card |
| `web/design/src/components/product/fleet-pi/pi/artifacts-panel.tsx` | Durable artifact cards |
| `web/design/src/components/product/fleet-pi/chat/beui-tool-normalizer.test.ts` | Normalizer tests |

See [the tool cards feature](features--tool-cards) for runtime-facing
data flow.
