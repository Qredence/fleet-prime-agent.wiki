# Tool cards

Active contributors: Zachary BENSALEM

## Purpose

Tool cards present agent activity without exposing runtime objects. The server
maps tool events into browser-safe tool parts; the design package normalizes
those parts into status, input, output, diff, approval, question, and artifact
views.

## Flow

`web/server/src/event-mapper.ts` categorizes names into system, kernel, MCP,
RLM, plan, question, or custom tools and emits `tool` frames. The browser
reducer stores those parts on an assistant message. `web/design/src/components/product/fleet-pi/chat/beui-tool-normalizer.ts`
extracts structured values, parses unified diffs and todos, and selects a
language. `BeuiToolRenderer` and registry components render the result.

The main activity grouping is in
`web/design/src/components/product/fleet-pi/chat/fleet-pi-agent-chat.tsx`.
Durable outputs also enter the session presentation and appear in the
Artifacts or REPL panels.

## Tool families

| Family | Browser presentation |
| --- | --- |
| Bash and file tools | Command output, source path, diff lines |
| IPython | Numbered code cells with output and status |
| Plans and todos | Todo state and Execute/Refine controls |
| Questions and approvals | Pending dialog or confirmation controls |
| MCP and custom tools | Structured input/output fallback |
| OpenUI | Validated rendered document and artifact action |

## Entry points for modification

Add or change protocol tool shapes in
`web/protocol/src/fleet-contract.ts`, map runtime names in
`web/server/src/event-mapper.ts`, and add normalization/rendering in
`web/design/src/components/product/fleet-pi/chat/`. Keep the generic renderer
usable for unknown tools and add normalizer/fixture tests.

## Key source files

| File | Purpose |
| --- | --- |
| `web/server/src/event-mapper.ts` | Runtime tool categorization and frames |
| `web/protocol/src/chat-types.ts` | Loose browser message/tool types |
| `web/protocol/src/fleet-contract.ts` | Strict tool and event contract |
| `web/design/src/components/product/fleet-pi/chat/beui-tool-normalizer.ts` | Tool projection |
| `web/design/src/components/product/fleet-pi/chat/beui-tool-renderer.tsx` | Tool cards |
| `web/design/src/components/product/fleet-pi/chat/fleet-pi-agent-chat.tsx` | Turn grouping |
| `web/design/src/components/registry/beui/agents/tools/ipython-tool.tsx` | IPython renderer |
| `web/design/src/components/product/fleet-pi/pi/artifacts-panel.tsx` | Durable artifact view |

See [tool cards in the design package](packages--web-design--tool-cards).
