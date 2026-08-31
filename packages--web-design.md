# Web design system

**Active contributors:** Zachary BENSALEM

## Purpose

`web/design` (package `@prime-agent/web-design`, private workspace package) is the single home for every visual and interactive surface of the Fleet web product: UI primitives, the chat component families, right-panel and settings surfaces, OpenUI rendering, and shared style tokens. It is browser code only — it talks HTTP through [web app](packages--web-app) callers and never imports `prime-agent` (see [web interface boundaries](how-to-contribute--patterns-and-conventions)). The package is consumed by `web/app` via subpath exports; nothing outside the workspace depends on it.

The design system is deliberately split into layers so that third-party registry code stays auditable while product code stays small:

- `src/components/ui` — base primitives (shadcn-style, built on `@base-ui/react`).
- `src/components/registry` — vendored/forked component libraries (`beui`, `assistant-ui` elements) tracked with checksums in `web/design/component-sources.json`.
- `src/components/openui` — generative-UI rendering (see [openui](packages--web-design--openui)).
- `src/components/product/fleet-pi` — the Fleet product surface: chat, panels, settings (see [tool cards](packages--web-design--tool-cards) and [panels and settings](packages--web-design--panels-settings)).
- `src/lib`, `src/hooks`, `src/styles` — shared utilities, hooks, and the Tailwind entry.

## Key abstractions

- `@prime-agent/web-design` exports map (`web/design/package.json`) — the public surface: `./globals.css`, `./components/ui/*`, `./components/registry/beui/*`, `./components/registry/assistant-ui/*`, `./components/openui/*`, `./components/product/*`, `./lib/*` (`canvas-utils`, `ease`, `layout-constants`, `notify`, `springs`, `shimmer-styles`, `ui-preferences`, `utils`, `workspace-path-nav`, `lib/hooks/*`), `./lib/pi/chat-helpers`, and `./hooks/*`. Anything not listed there is private to the package.
- `SETTINGS_SECTIONS` and `RIGHT_PANEL_REGISTRY` — registries that define, respectively, the settings nav and the right-panel tab set (see [panels and settings](packages--web-design--panels-settings)).
- `openUILibrary` — the OpenUI component library (`web/design/src/components/openui/openui-library.tsx`) from which the generated contract in `web/protocol` is derived.
- Surface tokens — `paper`, `floating`, `field`, `ghostButton`, `pressable`, `iconSwap`, `labelSwap` and friends in `web/design/src/lib/surfaces.tsx`, plus the elevation helpers in `web/design/src/lib/elevated.tsx`, `web/design/src/lib/surface-classes.tsx`, and `web/design/src/lib/surface-context.tsx`.
- `UiPreferences` (`web/design/src/lib/ui-preferences.ts`) — localStorage-backed preferences (`density`, `motion`, `transcript`, `confirmSessionDelete`) under `fleet-prime:v1:ui-preferences`.
- `ChatModelOption` and thinking-level helpers (`web/design/src/lib/pi/chat-helpers.ts`) — the shared model-selection vocabulary, chat modes (`agent`, `plan`, `harness`), and session-label normalization.

## How it works

The package is a plain workspace package with no build step of its own: `web/app` compiles it in place through its exports map, and the Tailwind entry `web/design/src/styles/globals.css` is imported by `web/app`'s root route (`web/app/src/routes/__root.tsx`) with `?url`. That CSS file is the single style entry: it imports `tailwindcss`, `tw-animate-css`, `shadcn/tailwind.css`, `@openuidev/react-ui` styles, Inter Variable, the beui/agent stylesheets, and `tw-shimmer`, and it declares `@source "../../../app/**/*.{ts,tsx}"` so Tailwind also scans `web/app` class usage. Design tokens (`--surface-1..8`, semantic colors, radii, typography scale) live in its `@theme inline` block; dark mode is a `.dark` class variant.

Registry components are not hand-copied blindly. `web/design/component-sources.json` records each vendored source (`@beui/agents` forked, `@beui/motion` patched, `@assistant-ui/elements` forked), the reviewed revision, and the local patches; `web/design/components.json` configures the shadcn CLI (`style: base-nova`, registries `@beui` and `@assistant-ui`). Contract checks keep the surface honest and run as part of the repo-wide `pnpm run check`:

- `check:components` (`scripts/component-contract-check.ts` + fixtures) validates component prop contracts, with documented `widePropExceptions`.
- `check:registries` (`scripts/component-registry-check.ts`) validates registry consistency.
- `check:openui` regenerates/validates the OpenUI contract (see [openui](packages--web-design--openui)).
- `check:message-identities` and `check:agent-plan-contract` guard chat message-turn identity and agent-plan presentation contracts.

```mermaid
graph LR
    A["web/app routes and lib/pi"] -->|"imports subpaths"| B["@prime-agent/web-design"]
    A -->|"imports types and schemas"| P["@prime-agent/web-protocol"]
    B --> P
    B --> C["src/components/ui<br/>base primitives"]
    B --> R["src/components/registry<br/>beui + assistant-ui"]
    B --> O["src/components/openui<br/>generative UI"]
    B --> F["src/components/product/fleet-pi<br/>chat, panels, settings"]
    C --> S["src/styles/globals.css<br/>Tailwind 4 + tokens"]
    R --> C
    O --> C
    F --> C
    F --> R
    F --> O
```

`web/app` consumes the package lazily where it matters: the settings dialog, tool renderer, and generative-text renderer are all `lazy()` chunk boundaries from `web/app/src/lib/pi/chat-workspace-shell.tsx` and `web/design/src/components/product/fleet-pi/chat/fleet-pi-agent-chat.tsx`, satisfying the eager-graph bundle contract enforced by `check-bundle-budget.mjs`.

## Integration points

- [Web app](packages--web-app) — the only consumer; wires `RightPanelProvider`, `ChatApp`/`FleetPiAgentChat`, `FleetSessionSidebar`, `SettingsDialog`, `MotionRuntime`, `Toaster`, and `NotFoundPage` from this package.
- [Tool cards](packages--web-design--tool-cards) — the chat tool-card family owned here.
- [Panels and settings](packages--web-design--panels-settings) — right-panel registry, launcher, and the settings dialog.
- [OpenUI artifacts](features--openui-artifacts) — generative-UI rendering and HTML artifacts.
- [Web protocol](packages--web-protocol) — supplies `chat-protocol`, `fleet-contract`, and the generated OpenUI schema consumed by the components here.
- [Streaming chat](features--streaming-chat) — the chat surfaces that render mapped SSE events.
- [Session presentation](features--session-presentation) — presentation types rendered by `AgentActivity`, `FleetReasoningPanel`, and the artifacts panel.

## Entry points for modification

- Adding a base primitive: place it under `web/design/src/components/ui/`, export it through the `./components/ui/*` subpath (already wildcard), and use the shadcn CLI config in `web/design/components.json` when pulling from a registry.
- Adding a product component: place it under `web/design/src/components/product/fleet-pi/`, add an explicit subpath export in `web/design/package.json` if consumed by `web/app`, and respect the lazy-chunk boundaries expected by the bundle contract.
- Vendoring/updating registry code: update the tree under `web/design/src/components/registry/`, then update `web/design/component-sources.json` (status, checksum, notes) so the fork/patch provenance stays truthful.
- Style/token changes: edit `web/design/src/styles/globals.css` (`@theme inline` tokens) or the surface token modules in `web/design/src/lib/`.
- Contract failures: run the relevant `check:*` script from `web/design/package.json` and fix either the component or the fixture; the OpenUI contract is regenerated, not hand-edited.

## Key source files

| File | Purpose |
| --- | --- |
| `web/design/package.json` | Exports map, styling/runtime dependencies, and the `check:*` contract scripts. |
| `web/design/components.json` | shadcn CLI config: `base-nova` style, `@beui` and `@assistant-ui` registries, lucide icons. |
| `web/design/component-sources.json` | Provenance ledger for vendored registry trees (forked/patched, checksums, exceptions). |
| `web/design/src/styles/globals.css` | Tailwind 4 entry, design tokens, dark variant, and `@source` scanning of `web/app`. |
| `web/design/src/lib/surfaces.tsx` | Shared surface/interaction class tokens and label-swap primitives. |
| `web/design/src/lib/ui-preferences.ts` | `UiPreferences` type, defaults, and localStorage read/write. |
| `web/design/src/lib/pi/chat-helpers.ts` | `ChatModelOption`, thinking levels, chat modes, session-label helpers. |
| `web/design/src/lib/layout-constants.ts` | Panel breakpoint (`CHAT_PANEL_BREAKPOINT_PX = 960`) and breakpoint-synced class strings. |
| `web/design/src/lib/canvas-utils.ts` | Right-panel type alias, resizable-canvas width clamping/storage, theme preference handling. |
| `web/design/src/lib/notify.ts` | Toast facade over `web/design/src/components/ui/toast.tsx`. |
