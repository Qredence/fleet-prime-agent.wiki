# Web design

Active contributors: Zachary BENSALEM

## Purpose

`@prime-agent/web-design` is the component library for the Fleet web product. It contains everything visual: the chat shell, message and tool-card rendering, the session sidebar, the right panels (workspace, artifacts, resources, session insights), the settings dialog, the generative-UI (OpenUI) system, and the animation and primitive layers beneath them. It is a private, un-built package: there is no compile step and no `dist`; consumers import TypeScript/TSX source directly through the package `exports` map and tsconfig path aliases.

The only in-repo consumer is [`@prime-agent/web`](packages--web-app) (the TanStack Start app). The design package never imports `prime-agent` or any engine code; its contract with the runtime is the typed frames in `@prime-agent/web-protocol` (see [architecture](overview--architecture)).

The package is the largest in the repo: ~250 source files, ~43k lines (src + scripts). The biggest single files are `session-sidebar.tsx` (2104 lines), `ai-sidebar.tsx`, `animated-sidebar.tsx`, and `openui-library.tsx` (952 lines).

## Directory layout

```
web/design/
  package.json            exports map, check:* scripts
  components.json         shadcn CLI config (style base-nova, registries @beui + @assistant-ui)
  scripts/                rendering contract checks (tsx, run via npm run check:rendering)
  src/
    styles/globals.css    Tailwind 4 theme, imported once by the app
    components/
      agents/             chat shell: message turns, tool cards, input bar, streaming
      fleet-pi/           Fleet product composition: sidebar, chat, panels, layout, settings
      openui/             generative UI: defineComponent registry, renderer, HTML artifact
      motion/             animated components built on motion/react
      elements/           mid-level chat elements: composer, model selector, plans
      *.tsx (root)        shadcn/Base-UI primitives: button, dialog, tabs-subtle, slider, sonner...
    lib/                  utils, canvas/panel width persistence, easing + spring tokens,
                          workspace-path-nav, ui-preferences, pi/chat-helpers
    hooks/                use-mobile, use-proximity-hover
```

## Package exports map

Defined in `web/design/package.json`. Wildcards expose whole trees; a handful of `lib/` modules are listed explicitly. Everything resolves into `src/` with no build.

| Export | Target | Notes |
| --- | --- | --- |
| `./globals.css` | `src/styles/globals.css` | Tailwind 4 theme; imports `agent-ui.css`, `fleet-pi-agent-chat.css`, `discrete-tab.css`, OpenUI layered styles |
| `./components/fleet-pi/*` | `src/components/fleet-pi/*` | Fleet-specific composition |
| `./components/agents/*` | `src/components/agents/*` | generic chat shell |
| `./components/openui/*` | `src/components/openui/*` | generative UI |
| `./components/*` | `src/components/*` | everything else, incl. root primitives |
| `./lib/*` (explicit entries) | canvas-utils, ease, favicon, horizontal-resize, workspace-path-nav, layout-constants, notify, utils, springs, shimmer-styles, ui-preferences, pi/chat-helpers | individual files |
| `./lib/hooks/*`, `./lib/pi/*`, `./hooks/*` | matching trees | wildcard exports |

`tsconfig.json` maps `@prime-agent/web-design/*` to `./src/*` and `@prime-agent/web-protocol/*` to `../protocol/src/*`, so intra-workspace imports resolve without a package build.

## Component families

### components/agents: generic chat shell

The layer that knows how to render a `ChatMessage[]` stream regardless of product. Key pieces:

- `chat-app.tsx`: thin shell that wraps `AnimatedSidebarProvider` (from motion) with a rounded bordered surface.
- `message-turns.tsx`: `UserTurn`, `AssistantTurn`, and the pure `buildAssistantElements()` walk that turns normalized assistant parts into React elements: groups nested Task/Agent child tools, suppresses `tool-TaskOutput`, joins text parts into one trailing markdown block, and computes stable element keys (`getAssistantToolElementKey`).
- `message.tsx`, `message-bubble.tsx`, `user-message.tsx`, `message-toolbar.tsx`, `message-scroller.tsx` (+ `message-scroller-rail.ts`): message layout, hover copy/timestamp toolbar, and the auto-following scroll container.
- `streaming-response.tsx`: wraps a turn body with streaming/complete/error status, copy action, and feedback controls.
- `input-bar.tsx` (+ `input/` parts: attachment button, effort picker, mode selector, model picker, question bar, send button, suggestions): the composer used by the generic shell.
- `tools/`: tool-card registry and dispatch; detailed in [tool cards](packages--web-design--tool-cards).
- `todo-list.tsx`, `tool-approval.tsx`, `tool-result.tsx`, `image-generation.tsx`, `citations.tsx`, `file-diff.tsx`, `code-block.tsx`, `markdown.tsx`: presentational cards reused by both dispatch layers.
- `question/`: `tool-Question` rendering and prompt configuration.
- `agent-activity/`: the collapsible activity trace row (search/edit/run items) shown under streaming turns.
- `ai-sidebar.tsx`: a 33k generic AI sidebar used as the base of the Fleet session sidebar.
- `utils/`: `chat-message-parts.ts` part guards, `tool-part-normalizer.ts` (parses stringified JSON in `input`/`output`/`result`), `format-tool.ts` (`getToolStatus`, elapsed time).

### components/fleet-pi: Fleet product composition

Fleet-specific wiring over the generic shell. Detailed sub-pages: [panels and settings](packages--web-design--panels-settings), [tool cards](packages--web-design--tool-cards).

- `session-sidebar.tsx` (2104 lines): project + session navigation: `FleetSessionSidebar` composes `AISidebar` onto `motion/animated-sidebar`, with project folders, session lists, rename/delete dialogs, thread search, and new-project flows. Pure sorting/visibility helpers live in `session-sidebar-model.ts`.
- `chat/`: `fleet-pi-agent-chat.tsx` (the Fleet chat surface: turn grouping, welcome state, suggestions, activity items, reasoning panel), `fleet-pi-input-bar.tsx` + `fleet-pi-input-bar-state.tsx` (slash commands, mentions, thinking-level picker state), `fleet-pi-tool-renderer.tsx` (dispatch chain entry point), `beui-tool-normalizer.ts` + `beui-tool-renderer.tsx` (payload-first card rendering), `fleet-turn-status.tsx`, `fork-picker-dialog.tsx`.
- `pi/`: settings dialog (`settings-dialog.tsx` + `settings-sections.ts` + `config-panel/sections`), the right panels (`workspace-panel.tsx`, `artifacts-panel.tsx`, `resources-panel.tsx`, `session-insights-panel.tsx`, `right-panel-launcher.tsx`), `prime-agent-artifacts.ts` (artifact run derivation/diff), `open-project-folder-dialog.tsx`, `resizable-canvas.tsx`.
- `layout/`: `chat-workspace-layout.tsx` (header + chat column + panel grid), `chat-header.tsx` (logo, account menu, session controls), `right-panel-context.tsx` (three contexts), `right-panel-registry.tsx` (the four panel definitions), `right-panel-shell.tsx` (renders active panel on desktop + mobile).
- `primitives/`: `chrome-pill.tsx`, `discrete-tab.tsx`, `item-row.tsx`, `settings-pane.tsx`, `surface.tsx`, `centered-loader.tsx`.
- `ui-error-boundary.tsx`: `react-error-boundary` wrapper used around OpenUI rendering.

### components/openui: generative UI

The OpenUI component system: a `defineComponent` registry (`openui-library.tsx`, 31 components with zod prop schemas), the `GenerativeTextRenderer` that splits assistant text into markdown and `openui` fence segments, the `HtmlArtifact` CSP-sandboxed iframe renderer, plus `charts.tsx`, `data.tsx` (DataTable/MetricGroup), and `tones.ts`. Covered in [OpenUI component system](packages--web-design--openui).

### components/motion: animated building blocks

Built on `motion/react`, all sharing the tokens in `lib/ease.ts` and `lib/springs.ts`:

- `animated-sidebar.tsx` (31k): full sidebar provider + compound components (rail, trigger, menu, groups) with collapse morphing, keyboard shortcut, and mobile offcanvas.
- `file-tree.tsx`: animated folder/file tree used by the workspace panel.
- `action-swap.tsx`, `action-swap-roll.tsx`: icon/label swap transitions.
- `context-menu.tsx`, `combobox/` + `combobox.tsx`, `animated-select.tsx`, `popover-morph.tsx`, `preview-rail.tsx`, `project-folder.tsx`, `magnetic.tsx`, `shared-layout-bg.tsx`, `validated-input.tsx`, `checkbox.tsx`, `radio.tsx`, `text-shimmer.tsx`.
- `runtime.tsx`: `MotionRuntime` (`LazyMotion` + `domMax`), also used by the render-check harness.

### components/ root and elements/

- Root (`button.tsx`, `dialog.tsx`, `alert-dialog.tsx`, `tabs-subtle.tsx`, `slider.tsx`, `sonner.tsx`, `sidebar.tsx`, `command.tsx`, `sheet.tsx`, `chart.tsx`, `select.tsx`, `field.tsx`, …): shadcn/Base-UI style primitives installed through the `components.json` CLI config (style `base-nova`, `@beui` and `@assistant-ui` registries).
- `elements/`: mid-level chat elements: `composer.tsx` (composer primitives + slash/mention matching), `model-selector.tsx`, `fleet-agent-plan.tsx` / `agent-plan.tsx`, `fleet-reasoning-panel.tsx` / `reasoning-panel.tsx`, `prompt-suggestions.tsx`, `thread-search.tsx`, `thinking-indicator.tsx`.

### lib/ and hooks/

- `utils.ts`: `cn()` with a `tailwind-merge` extension that registers the Fleet type-scale tokens (`text-label`, `text-body`, …) as font-size utilities.
- `canvas-utils.ts`: right-panel width clamping + localStorage persistence (`fleet-prime:v1:right-panel-width`), theme preference (`fleet-prime:v1:theme-preference`) with `applyThemePreference`.
- `workspace-path-nav.ts`: sandbox-prefix stripping and `agent-workspace/` path normalization; decides whether a tool path opens the workspace or artifacts panel.
- `ui-preferences.ts`: `fleet-prime:v1:ui-preferences` (density, motion, transcript follow, delete confirm).
- `pi/chat-helpers.ts`: model/thinking-level option mapping, chat modes, queue labels, session label normalization.
- `layout-constants.ts`: panel breakpoint (960px), header heights, canvas viewport ratio, prebuilt Tailwind breakpoint classes.
- `ease.ts`, `springs.ts`: shared motion tokens (enter springs + exit tweens, press/swap/panel/layout/glide springs).
- `hooks/use-hover-capable.ts`, `hooks/use-hydrated.ts`, `src/hooks/use-mobile.ts`, `src/hooks/use-proximity-hover.ts`.

### scripts/: rendering contract checks

Plain `tsx` scripts run through the package `check:*` scripts and `npm run check:rendering` (root runs message-identities + openui; `web/package.json` additionally runs components + agent-plan-contract). See [tooling](how-to-contribute--tooling) for the CI context.

| Script | Guards |
| --- | --- |
| `message-turn-identity-check.tsx` | React key identity rules for assistant tool elements (toolCallId authoritative, unkeyed fragments append-stable) |
| `generate-openui-contract.ts` | OpenUI library spec/JSON schema stay in sync with generated files in `web/protocol` (`--check` mode) |
| `openui-render-check.tsx` | canned OpenUI program parses, renders statically, and paints recharts SVG in happy-dom |
| `component-contract-check.ts` | no duplicate basenames under `src/` and no dead files (doctor.config.jsonc waivers respected) |
| `agent-plan-contract-check.ts` | `fleetAgentPlanPresentation` step/activeIndex mapping |

## Key abstractions

| Abstraction | Lives in | What it gives you |
| --- | --- | --- |
| Turn element builder | `agents/message-turns.tsx` | pure parts → elements walk; nested tool grouping; stable keys |
| Tool dispatch | `agents/tools/tool-renderer.tsx` | part type → specialized card / MCP / custom renderer / registry row |
| BEUI normalizer | `fleet-pi/chat/beui-tool-normalizer.ts` | payload-first `NormalizedFleetToolPart` with typed detail kinds |
| Right panel registry | `fleet-pi/layout/right-panel-registry.tsx` | four panels behind one `RightPanelContentProps` surface |
| OpenUI library | `openui/openui-library.tsx` | 31 `defineComponent` defs with zod schemas; generated prompt spec |
| Chat workspace layout | `fleet-pi/layout/chat-workspace-layout.tsx` | header/chat-column/panel grid with CSS variable chrome offsets |
| Animated sidebar | `motion/animated-sidebar.tsx` | collapsible sidebar provider used by `ChatApp` and the session sidebar |

## How it works

Consumption is source-direct: the app imports like `@prime-agent/web-design/components/fleet-pi/session-sidebar` and Vite compiles the TSX from `web/design/src`. There is no bundling of the design package itself; its `typecheck` script is the only per-package gate, run as part of `pnpm --dir web run typecheck` inside `npm run check:web`.

```mermaid
graph TD
    App[web/app routes + lib/pi hooks] -->|composes| FleetPi[fleet-pi: sidebar, chat, panels, layout]
    FleetPi -->|extends| Agents[agents: message turns, input bar]
    FleetPi -->|extends| Motion[motion: animated-sidebar, file-tree]
    Agents -->|dispatches| Tools[agents/tools: registry + cards]
    Agents -->|dispatches| OpenUI[openui: renderer + library]
    OpenUI -->|validates via| Protocol[web/protocol: openui-artifact]
    FleetPi -->|types only| Protocol
    Agents -->|built on| Root[root primitives: button, dialog, tabs-subtle]
```

The layering is one-directional: `fleet-pi` composes `agents`, `motion`, `elements`, and root primitives; `agents` composes root primitives and `openui` (for inline text rendering); nothing below `fleet-pi` imports from it. The `component-contract-check.ts` script enforces that every file is imported somewhere, which keeps dead variants out of the tree.

## Integration points

- **web/app**: `web/app/src/routes/index.tsx` mounts `FleetSessionSidebar`, `ChatWorkspaceLayout`, `RightPanelProvider`/`RightPanelShell`, `SettingsDialog`, and the Fleet chat from `web/app/src/lib/pi/chat-panel.tsx`. The app owns data (hooks under `web/app/src/lib/pi/`) and passes it down through the design package's props and contexts. See [web app](packages--web-app).
- **web/protocol**: all wire types (`ChatMessage`, `ChatStatus`, `PrimeAgentSessionPresentation`, `QueueState`, provider/settings responses) and behavioral contracts (`OpenPanelActionSchema`, `validateAndNormalizeOpenUIHtmlArtifact`) come from `@prime-agent/web-protocol`. The design package writes generated files into it: `web/protocol/src/openui-signatures.ts` and `openui-schema.generated.json` (produced by `generate-openui-contract.ts`, consumed by the server-side OpenUI prompt).
- **Upstream UI libraries**: `@openuidev/react-lang` + `@openuidev/react-ui` (generative UI runtime), `@assistant-ui/react` 0.15.x (dependency; primitives under elements), `@base-ui/react` + `shadcn` (root primitives), `motion` (animation), `recharts` (OpenUI charts), `streamdown`/`shiki` (markdown/code in `agents/markdown.tsx` and `code-block.tsx`), `@pierre/diffs` (diff rendering).

## Entry points for modification

- Add a tool card: [tool cards](packages--web-design--tool-cards), section "Adding a tool card".
- Add or change a right panel / settings section: [panels and settings](packages--web-design--panels-settings).
- Add an OpenUI component available to the model: [OpenUI component system](packages--web-design--openui), section "Adding a component".
- Add a shadcn primitive: `npx shadcn add` with `web/design/components.json` (aliases already point at this package; do not run installs at the repo root).
- Change motion feel: adjust `lib/ease.ts` / `lib/springs.ts` tokens rather than per-component transitions.

## Key source files

| File | Role |
| --- | --- |
| `web/design/package.json` | exports map, dependencies, check scripts |
| `web/design/components.json` | shadcn CLI config |
| `web/design/src/styles/globals.css` | Tailwind 4 theme and CSS imports |
| `web/design/src/components/agents/message-turns.tsx` | turn grouping + element builder |
| `web/design/src/components/agents/tools/tool-registry.ts` | tool metadata registry + MCP parsing |
| `web/design/src/components/agents/tools/tool-renderer.tsx` | tool part dispatch |
| `web/design/src/components/fleet-pi/session-sidebar.tsx` | Fleet session/project sidebar |
| `web/design/src/components/fleet-pi/chat/fleet-pi-agent-chat.tsx` | Fleet chat surface |
| `web/design/src/components/fleet-pi/layout/right-panel-registry.tsx` | right panel definitions |
| `web/design/src/components/fleet-pi/pi/settings-dialog.tsx` | settings dialog shell |
| `web/design/src/components/openui/openui-library.tsx` | OpenUI component registry |
| `web/design/src/components/openui/openui-renderer.tsx` | segment renderer + actions |
| `web/design/src/components/motion/animated-sidebar.tsx` | animated sidebar system |
| `web/design/src/lib/canvas-utils.ts` | panel width + theme persistence |
| `web/design/src/lib/workspace-path-nav.ts` | workspace path normalization |
| `web/design/scripts/component-contract-check.ts` | dead-file / duplicate-name gate |
| `web/design/scripts/openui-render-check.tsx` | OpenUI render harness |

## Related

- [Architecture](overview--architecture): where the design package sits in the browser layer
- [Web app](packages--web-app): the host that composes these components
- [Tool cards](packages--web-design--tool-cards), [Panels and settings](packages--web-design--panels-settings), [OpenUI component system](packages--web-design--openui)
- [Tool cards UX](features--tool-cards), [OpenUI artifacts](features--openui-artifacts), [Session presentation](features--session-presentation)
- [Tooling](how-to-contribute--tooling): the rendering contract checks in CI
