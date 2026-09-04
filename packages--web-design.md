# Web design

Active contributors: Zachary BENSALEM

## Purpose

`@prime-agent/web-design` is Fleet's reusable React presentation package. It
contains the product workspace, chat rendering, session sidebar, right panels,
settings, OpenUI renderers, assistant-ui/beUI registry components, and shared
styles. It consumes browser-safe values from `web/protocol`; it does not import
the Prime Agent execution runtime.

## Directory layout

```text
web/design/src/
├── components/product/fleet-pi/
│   ├── chat/             # Fleet chat, composer, tool presentation
│   ├── layout/           # workspace and right-panel layout
│   ├── pi/               # artifacts, resources, REPL, settings, subagents
│   ├── session-sidebar/  # project and session navigation
│   └── primitives/       # Fleet-specific small layout primitives
├── components/openui/    # OpenUI HTML and generative UI components
├── components/registry/
│   ├── assistant-ui/     # chat primitives and elements
│   └── beui/             # agent and motion registry
├── components/ui/        # shared UI controls
├── lib/pi/               # artifact, turn, and subagent helpers
├── styles/               # tokens and global CSS
└── hooks/                # reusable UI hooks
```

## Key abstractions

| Abstraction | File | Description |
| --- | --- | --- |
| `FleetPiAgentChat` | `web/design/src/components/product/fleet-pi/chat/fleet-pi-agent-chat.tsx` | Renders conversation turns, activity, tool parts, and actions |
| `FleetPiInputBar` | `web/design/src/components/product/fleet-pi/chat/fleet-pi-input-bar.tsx` | Composer with modes, suggestions, attachments, and queue controls |
| `FleetSessionSidebar` | `web/design/src/components/product/fleet-pi/session-sidebar/index.tsx` | Project/session navigation and dialogs |
| `RIGHT_PANEL_REGISTRY` | `web/design/src/components/product/fleet-pi/layout/right-panel-registry.tsx` | Ordered right-panel definitions and lazy components |
| `SettingsDialog` | `web/design/src/components/product/fleet-pi/pi/settings-dialog.tsx` | Sectioned settings editor |
| `normalizeFleetToolPart` | `web/design/src/components/product/fleet-pi/chat/beui-tool-normalizer.ts` | Normalizes loose tool parts into display data |
| `openUIPromptSpec` | `web/design/src/components/openui/openui-library.tsx` | Generative UI component registry |

## How it works

```mermaid
graph LR
    App["web/app workspace shell"] --> Layout["Fleet layout"]
    Layout --> Chat["FleetPiAgentChat"]
    Layout --> Sidebar["FleetSessionSidebar"]
    Layout --> Panels["Right panel registry"]
    Chat --> Normalize["Tool normalizer"]
    Normalize --> Cards["beUI / assistant-ui cards"]
    Panels --> OpenUI["OpenUI artifact views"]
    Protocol["web/protocol types"] --> Chat
    Protocol --> Panels
```

The design package keeps product composition separate from data fetching.
`web/app` passes messages, presentation, callbacks, and query results into
components. Components normalize the flexible runtime projection into stable
visual states, render tool output and diffs, and expose actions back to the
app.

Heavy panels, settings, and OpenUI surfaces are lazy-loaded by registries or
the app shell. `web/design/scripts/render-checks.mjs` runs the component,
OpenUI, plan, registry, and message-identity checks in parallel.

## Integration points

- `web/app/src/lib/pi/chat-workspace-shell.tsx` composes the package.
- `web/protocol/src/` supplies messages, tools, panels, providers, and
  presentation types.
- `web/app/src/lib/pi/use-chat-workspace-data.ts` supplies data and callbacks.
- OpenUI components call trusted panel actions through the action context.
- Design scripts validate generated contracts and fixtures.

## Entry points for modification

Change chat and tool visuals under
`web/design/src/components/product/fleet-pi/chat/`. Add a docked surface to
the registry and context files under
`web/design/src/components/product/fleet-pi/layout/`, then wire its data from
the app. Add settings behavior through the registry in
`web/design/src/components/product/fleet-pi/pi/settings-sections.ts` and its
section component.

## Key source files

| File | Purpose |
| --- | --- |
| `web/design/src/components/product/fleet-pi/chat/fleet-pi-agent-chat.tsx` | Conversation presentation |
| `web/design/src/components/product/fleet-pi/chat/fleet-pi-input-bar.tsx` | Composer |
| `web/design/src/components/product/fleet-pi/layout/right-panel-registry.tsx` | Panel registry |
| `web/design/src/components/product/fleet-pi/layout/right-panel-context.tsx` | Panel data/context |
| `web/design/src/components/product/fleet-pi/session-sidebar/index.tsx` | Sidebar |
| `web/design/src/components/product/fleet-pi/pi/settings-dialog.tsx` | Settings UI |
| `web/design/src/components/product/fleet-pi/chat/beui-tool-normalizer.ts` | Tool projection |
| `web/design/src/components/openui/openui-library.tsx` | OpenUI component definitions |
| `web/design/scripts/render-checks.mjs` | Design validation orchestration |

See [panels and settings](packages--web-design--panels-settings) and [tool cards](packages--web-design--tool-cards).
