# Web design

Active contributors: Zachary BENSALEM

## Purpose

`web/design` is `@prime-agent/web-design`, the standalone Qredence component library for Fleet Prime's chat product. It owns the fleet-pi application shell (sidebar, header, right panels, composer), the agent message/tool-card rendering pipeline, the OpenUI generative-UI component library, motion primitives, and the Tailwind 4 design tokens. The package is presentational and client-side only: it imports types from `@prime-agent/web-protocol` but never talks to the engine or the network, so it can render identically in TanStack Start, in scripts, and in tests. `web/app` consumes it through the subpath exports below.

## Directory layout

```
web/design/
├── package.json                 # export map + contract check scripts
├── components.json              # shadcn config
├── scripts/
│   ├── generate-openui-contract.ts   # emits protocol prompt spec + JSON schema (--check gate)
│   ├── openui-render-check.tsx       # parse + static + happy-dom render assertions
│   ├── component-contract-check.ts   # unique basenames + no dead files
│   ├── message-turn-identity-check.tsx # stable element keys + flat prop compatibility
│   └── agent-plan-contract-check.ts  # fleet-agent-plan adapter invariants
└── src/
    ├── styles/globals.css       # tailwind 4 entry, @theme tokens, oklch palette
    ├── hooks/                   # use-mobile, use-proximity-hover
    ├── lib/
    │   ├── pi/chat-helpers.ts   # model options, thinking levels, queue labels
    │   ├── canvas-utils.ts      # theme preference + panel width persistence
    │   ├── layout-constants.ts / springs.ts / ease.ts / shimmer-styles.ts
    │   └── workspace-path-nav.ts / safe-external-url.ts / notify.ts ...
    └── components/
        ├── agents/              # message + tool card system (see below)
        │   └── tools/           # tool renderer dispatch + registry
        ├── fleet-pi/            # application shell
        │   ├── chat/            # FleetPiAgentChat, input bar, tool renderer bridge
        │   ├── layout/          # ChatWorkspaceLayout, right-panel context/shell/registry
        │   ├── pi/              # panels (workspace/resources/artifacts), settings dialog
        │   ├── primitives/      # surface, chrome-pill, discrete-tab, item-row...
        │   ├── session-sidebar.tsx (+ session-sidebar-model.ts)
        │   └── chat-command-palette.tsx
        ├── openui/              # generative UI library + renderer + segmentation
        ├── elements/            # composer, plan/reasoning panels, model selector
        ├── motion/              # animated sidebar/select, action-swap, buttons, runtime
        └── ui primitives        # button, card, dialog, table, tooltip, sonner...
```

### Package export map (`web/design/package.json`)

| Export | Target |
| --- | --- |
| `./globals.css` | `src/styles/globals.css` (Tailwind entry consumed by `web/app/src/routes/__root.tsx`) |
| `./components/fleet-pi/*`, `./components/agents/*`, `./components/openui/*`, `./components/*` | Deep wildcard imports into `src/components/**` |
| `./lib/canvas-utils`, `./lib/ease`, `./lib/favicon`, `./lib/horizontal-resize`, `./lib/workspace-path-nav`, `./lib/layout-constants`, `./lib/notify`, `./lib/utils`, `./lib/springs`, `./lib/shimmer-styles`, `./lib/ui-preferences` | Individual lib modules |
| `./lib/hooks/*` | `src/lib/hooks/*` |
| `./lib/pi/chat-helpers`, `./lib/pi/*` | Shared chat helpers (model options, thinking levels, queue badges) |
| `./hooks/*` | `src/hooks/*` |

Scripts: `check:openui-contract` / `generate:openui-contract`, `check:openui` (contract + render harness), `check:message-identities`, `check:agent-plan-contract`, `check:components`.

## Key abstractions

| Abstraction | Location | Role |
| --- | --- | --- |
| `ChatApp` | `web/design/src/components/agents/chat-app.tsx` | Root shell wrapper providing `AnimatedSidebarProvider` and sidebar width CSS variable |
| `FleetSessionSidebar` | `web/design/src/components/fleet-pi/session-sidebar.tsx` | Projects/sessions tree with rename/delete/fork/browse callbacks; ordering helpers in `session-sidebar-model.ts` |
| `ChatWorkspaceLayout` | `web/design/src/components/fleet-pi/layout/chat-workspace-layout.tsx` | Grid shell: header slots (left/center/right) + chat column + right panel |
| `RIGHT_PANEL_REGISTRY` | `web/design/src/components/fleet-pi/layout/right-panel-registry.tsx` | Declarative per-panel definition (title, icon, testids, loading, refresh, render) for resources/workspace/artifacts |
| `RightPanelContext` + `RightPanelShell` | `.../layout/right-panel-context.tsx`, `right-panel-shell.tsx` | Panel state plumbing; renders desktop `ResizableCanvas` and mobile sheet from one definition |
| `FleetPiAgentChat` | `web/design/src/components/fleet-pi/chat/fleet-pi-agent-chat.tsx` | Conversation renderer: groups messages into turns, activity rail, reasoning panel, suggestions, error states |
| `FleetPiInputBar` (+ state hook) | `.../chat/fleet-pi-input-bar.tsx`, `fleet-pi-input-bar-state.tsx` | Composer with mode/model/effort pickers, attachments, workspace references, slash commands |
| `FleetPiToolRenderer` | `.../chat/fleet-pi-tool-renderer.tsx` | Entry dispatch: BEUI layer first, then `ToolRenderer` with `PI_TOOL_RENDERERS`; hides completed artifact tools and thinking |
| `ToolRenderer` + `toolRegistry` | `web/design/src/components/agents/tools/tool-renderer.tsx`, `tool-registry.ts` | `part.type -> specialized component / registry meta / generic fallback` dispatch |
| `BeuiToolRenderer` + `normalizeFleetToolPart` | `.../chat/beui-tool-renderer.tsx`, `beui-tool-normalizer.ts` | Normalizes any tool part into detail kinds (output/diff/todo/citations/image) rendered as BEUI cards |
| `openUILibrary` | `web/design/src/components/openui/openui-library.tsx` | 30-component OpenUI-lang library incl. trusted `PanelAction` (`fleet.open_panel`) |
| `GenerativeTextRenderer` + `segmentOpenUIContent` | `.../openui/openui-renderer.tsx`, `openui-utils.ts` | Splits assistant text into markdown vs ```openui``` fenced segments; per-block state, diagnostics, repair action |
| `MotionRuntime` | `web/design/src/components/motion/runtime.tsx` | `LazyMotion domMax` provider wrapping the app in `web/app/src/routes/__root.tsx` |
| `globals.css` tokens | `web/design/src/styles/globals.css` | Tailwind 4 `@theme inline` mapping of shadcn-style CSS variables (light/dark oklch) |

## How it works

### fleet-pi chat shell composition

The app mounts `ChatApp` (animated sidebar provider) containing `FleetSessionSidebar` plus `ChatWorkspaceLayout`. The layout's header receives left/center/right nodes from `use-chat-workspace-header`; its body is the conversation column and the `panel` slot, where `RightPanelShell` resolves the active `RightPanelState` against `RIGHT_PANEL_REGISTRY` — resources, workspace, and artifacts each declare their own loading/refresh/render. Panel content components (`web/design/src/components/fleet-pi/pi/workspace-panel.tsx` and siblings) take plain data props (`WorkspaceTreeResponse`, file loaders, selection state) so the shell stays free of fetching. `session-sidebar-model.ts` keeps pure ordering rules: sessions sort by `updatedAt` descending, collapsed lists show five entries but always include the active session, and projects order by latest session activity then registry order. `ChatCommandPalette` (Cmd/Ctrl+K) reuses the same callbacks for new/stop/resume/theme/panel actions.

`FleetPiAgentChat` groups the flat message list into user+assistant turns (`groupMessages`), derives an activity feed from messages, `PrimeAgentSessionPresentation`, and artifact runs, extracts the latest `tool-FleetReasoning` presentation into `FleetReasoningPanel`, and renders text via `GenerativeTextRenderer` (markdown + OpenUI). Turn keys come from `buildAssistantElements`/`getAssistantToolElementKey` in `message-turns.tsx` — stable identities even for parts without `toolCallId`, guarded by `scripts/message-turn-identity-check.tsx`.

### Tool-card dispatch architecture

Dispatch is layered, keyed on `part.type`:

1. `FleetPiToolRenderer` short-circuits `tool-Thinking`/`tool-FleetReasoning` (rendered elsewhere) and hides completed `tool-Bash`/`tool-IPython` cards once streaming ends (their details live in Artifacts).
2. Every other `tool-*` part goes to `BeuiToolRenderer` first. `normalizeFleetToolPart` inspects input/output shapes to classify a detail kind: diffs (`FileDiff`), todo/plan items (`TodoList` or `FleetAgentPlan` when executing), citations, generated images, otherwise structured output sections in a `ToolResult` terminal-style card. It falls back when there is no rich payload, when the part is a question, or when a `PlanWrite` still needs its Execute/Stay/Refine controls.
3. The fallback is `ToolRenderer` with `PI_TOOL_RENDERERS` — intentionally an empty table today, kept as the extension point so custom tools can register without touching the shell.
4. `ToolRenderer` switches on well-known types (`tool-Bash`, `tool-IPython`, `tool-Edit`/`tool-Write`, search trio, `tool-PlanWrite`, `tool-TodoWrite`, `tool-Question`, `tool-Agent`/`tool-Task` groups, `tool-Thinking`), parses MCP names (`tool-mcp__server__tool`) into `McpTool` or a custom renderer, consults `toolRegistry` for generic title/subtitle/icon metadata, and finally degrades to a name-only `GenericTool`.

Statuses normalize from `part.state` (`input-streaming` -> pending/streaming, `output-available`/`output-error` -> success/error).

### OpenUI generative components and contract checks

`openui-library.tsx` defines 30 components with zod prop schemas on top of `@openuidev/react-lang`: layout (Root/Stack/Grid/Group), text (Heading/Text/Badge/Callout/KeyValue/Metric/ProgressBar/List/CodeBlock), interaction (Button, Select, Switch, Input, Modal, Disclosure), data (Table, DataTable, MetricGroup), charts (BarChart, LineChart, DonutChart via recharts), plus Todo, Citation, and the fleet-specific `PanelAction`. `PanelAction` is the only privileged component: it triggers the `fleet.open_panel` action, whose params validate against `OpenPanelActionSchema` from `@prime-agent/web-protocol/fleet-contract`; `decodeOpenPanelActionMessage` recognizes the resulting `fleet-prime:open-panel:` message prefix on the app side and opens the requested panel. Safety rails live in the library: chart colors pass through `sanitizeChartColor` (rejecting style-tag breakouts), citations/URLs go through `isSafeExternalUrl` (rejecting `javascript:`/`data:`/`file:` schemes), and every render sits inside `UiErrorBoundary`.

Contract checks (all runnable via the package scripts):

- `scripts/generate-openui-contract.ts` serializes `openUILibrary.toSpec()` and `.toJSONSchema()` into `web/protocol/src/openui-signatures.ts` and `openui-schema.generated.json` (biome-formatted); `--check` mode fails CI when either file drifts, telling contributors to rerun `generate:openui-contract`.
- `scripts/openui-render-check.tsx` parses a canned program against the real schema, renders it statically and in happy-dom (stubbed rects so recharts paints), and asserts markup, segment-id stability of `segmentOpenUIContent`, sort/currency helpers, and XSS rejections.
- `scripts/component-contract-check.ts` enforces one home per non-conventional basename across `design/src` and that no file is unimported (waivers live in the repo-root `doctor.config.jsonc`).
- `scripts/message-turn-identity-check.tsx` locks turn-key stability and legacy flat props of `UserTurn`/`AssistantTurn`.
- `scripts/agent-plan-contract-check.ts` pins `fleetAgentPlanPresentation` behavior (steps + active index; `undefined` for out-of-order completion).

### Motion primitives

`motion/runtime.tsx` lazily loads Motion's `domMax` features once at the root. Components built on it: `animated-sidebar.tsx` (the collapsible session sidebar inset behind `ChatApp`), `animated-select.tsx`, `action-swap.tsx`/`action-swap-roll.tsx` (button label crossfades used by send/stop controls), `popover-morph.tsx`, `preview-rail.tsx`, `project-folder.tsx`, magnetic/validated inputs, and checkbox/radio/combobox variants. Shared easings and spring configs live in `web/design/src/lib/ease.ts` and `springs.ts`; shimmer text uses `tw-shimmer` wrappers (`text-shimmer.tsx`, `shimmer-styles.ts`).

### Styling approach

Tailwind 4 via `@tailwindcss/vite` in the consuming app. `web/design/src/styles/globals.css` imports `tailwindcss`, `tw-animate-css`, `shadcn/tailwind.css`, Inter Variable, feature CSS files (`agent-ui.css`, `fleet-pi-agent-chat.css`, `discrete-tab.css`), and `tw-shimmer`; declares `@source` globs over both `web/app` and `web/design` so class detection spans consumers; maps semantic variables in `@theme inline` (`--color-background`, `--color-primary`, radius scale, chart palette); and defines light/dark palettes in oklch under `:root`/`.dark`. Component-level tokens such as chrome pills, hit-area expanders, row surfaces, and header layering are class-variance-authority constants in `web/design/src/components/fleet-pi/styles/tokens.ts`. Utility helpers (`cn`, `layout-constants.ts`, `surfaces.tsx`) keep spacing concentric between panels and rows.

### How the app consumes it

`web/app` imports deep subpaths only — e.g. `@prime-agent/web-design/components/fleet-pi/session-sidebar`, `.../chat/fleet-pi-agent-chat`, `@prime-agent/web-design/lib/pi/chat-helpers`, `@prime-agent/web-design/lib/notify` — and the stylesheet once as `?url` in the root route. All props crossing the boundary are typed from `@prime-agent/web-protocol`, keeping the design package decoupled from `web/server` and the vendored engine. Playwright e2e selectors referenced by the app tests (`data-testid`s like `pi-workspace-canvas`, `workspace-tree`) originate here.

## Integration points

- Consumed exclusively by `web/app` (composition described in [packages/web-app](packages--web-app)).
- Types and zod schemas come from `@prime-agent/web-protocol`; generated OpenUI artifacts land in `web/protocol/src/` ([packages/web-protocol](packages--web-protocol)).
- Tool part semantics (`part.type`, `part.state`, `tool-Question`, `PlanWrite` decision fields) mirror the server event mapper ([packages/web-server](packages--web-server)); feature-level view in [features/tool-cards](features--tool-cards).
- Plan card persistence flow touches `PUT /api/chat/session` from the app side; this package only renders the resulting parts ([features/sessions-and-branching](features--sessions-and-branching)).
- Waivers for intentionally unreferenced exports are registered in the repo-root `doctor.config.jsonc` and enforced by `scripts/component-contract-check.ts`.

## Entry points for modification

- New tool card: add a branch in `web/design/src/components/agents/tools/tool-renderer.tsx` (or extend `normalizeFleetToolPart` detail kinds) rather than special-casing inside `fleet-pi-tool-renderer.tsx`.
- New generative UI component: `defineComponent` in `web/design/src/components/openui/…`, register in `openUILibrary`, run `pnpm --dir web --filter @prime-agent/web-design generate:openui-contract`, then confirm `check:openui` passes.
- New right panel: add an entry to `RIGHT_PANEL_REGISTRY` plus a `RightPanelState` value in `@prime-agent/web-design/lib/canvas-utils` and matching keybinding defaults in the app.
- Styling changes start in `web/design/src/styles/globals.css` (tokens) or `fleet-pi/styles/tokens.ts` (component classes); avoid ad-hoc hex values in components.
- Any structural move must keep basenames unique and files imported, or `check:components` will fail the build.

## Key source files

| Path | Responsibility |
| --- | --- |
| `web/design/package.json` | Subpath export map + contract check scripts |
| `web/design/src/styles/globals.css` | Tailwind 4 entry, token mapping, light/dark palettes |
| `web/design/src/components/agents/chat-app.tsx` | Shell root with animated sidebar provider |
| `web/design/src/components/fleet-pi/layout/chat-workspace-layout.tsx` | Header + chat column + panel grid |
| `web/design/src/components/fleet-pi/layout/right-panel-registry.tsx` | Resources/workspace/artifacts panel definitions |
| `web/design/src/components/fleet-pi/layout/right-panel-shell.tsx` | Desktop/mobile panel rendering from the registry |
| `web/design/src/components/fleet-pi/session-sidebar.tsx` | Projects and sessions tree UI |
| `web/design/src/components/fleet-pi/session-sidebar-model.ts` | Pure session/project ordering rules |
| `web/design/src/components/fleet-pi/chat-command-palette.tsx` | Cmd/Ctrl+K command surface |
| `web/design/src/components/fleet-pi/chat/fleet-pi-agent-chat.tsx` | Conversation turn grouping and activity rail |
| `web/design/src/components/fleet-pi/chat/fleet-pi-input-bar.tsx` (+ `-state`) | Composer, pickers, attachments, slash commands |
| `web/design/src/components/fleet-pi/chat/beui-tool-normalizer.ts` | Tool part -> detail-kind normalization |
| `web/design/src/components/fleet-pi/chat/beui-tool-renderer.tsx` | Rich BEUI tool card rendering |
| `web/design/src/components/fleet-pi/chat/fleet-pi-tool-renderer.tsx` | Top-of-funnel tool dispatch and suppression rules |
| `web/design/src/components/fleet-pi/pi/tool-renderers.tsx` | `PI_TOOL_RENDERERS` extension table (currently empty) |
| `web/design/src/components/agents/tools/tool-renderer.tsx` | Canonical `part.type` switch + fallback chain |
| `web/design/src/components/agents/tools/tool-registry.ts` | Title/subtitle/icon metadata and MCP name parsing |
| `web/design/src/components/openui/openui-library.tsx` | 30-component OpenUI definition set incl. `PanelAction` |
| `web/design/src/components/openui/openui-renderer.tsx` | Segment renderer, diagnostics, open-panel decoding |
| `web/design/src/components/openui/openui-utils.ts` | Fenced-block segmentation with stable ids |
| `web/design/scripts/generate-openui-contract.ts` | Protocol artifact generation/check gate |
| `web/design/scripts/openui-render-check.tsx` | Parse/static/DOM render harness with security assertions |
| `web/design/scripts/component-contract-check.ts` | Basename uniqueness + dead-file gate |
| `web/design/src/components/motion/runtime.tsx` | LazyMotion provider used app-wide |
