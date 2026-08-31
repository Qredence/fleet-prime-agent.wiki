# Panels and settings

**Active contributors:** Zachary BENSALEM

## Purpose

Every non-chat surface of the Fleet UI lives in `web/design`: the right-panel system (Resources, Workspace, Artifacts, Session insights), the launcher/tabs that drive it, and the settings dialog with its provider, model, sandbox, and resource configuration sections. This page covers those components and the context plumbing that connects them to [web app](packages--web-app) state. The data behind them (APIs, daemon commands) is covered in [web API](api--web-api) and [providers and models](features--providers-and-models).

![Fleet Prime web app — command palette opening the right panels](images/web-app-command-palette.png)

## Key abstractions

- `RIGHT_PANEL_REGISTRY` / `RIGHT_PANEL_DEFINITIONS` (`web/design/src/components/product/fleet-pi/layout/right-panel-registry.tsx`) — the registry of the four panels: `resources` (badge from resources), `workspace`, `artifacts` (badge from artifacts), `session-insights`. Each definition carries `order`, `title`, `commandLabel`, `commandKeywords` (for the command palette), icons, test ids, badge/loading/refresh sources, and a lazily imported `component`.
- `RightPanel` type (`web/design/src/lib/canvas-utils.ts`, aliasing `RightPanelState` from `web/protocol`) — `resources | workspace | artifacts | session-insights | null`; `null` means closed.
- `RightPanelLauncher` / `RightPanelTabsFromContext` / `MobilePanel` (`web/design/src/components/product/fleet-pi/pi/right-panel-launcher.tsx`) — the tab strip, reopen trigger, and mobile `<dialog>` panel.
- `RightPanelProvider` and the three contexts (`web/design/src/components/product/fleet-pi/layout/right-panel-context.tsx`) — `ChatPanelDataContext`, `WorkspaceTreeContext`, and `SettingsActionsContext` with hooks `useChatPanelDataContext`, `useWorkspaceTreeContext`, `useSettingsActionsContext`.
- `SettingsDialog` (`web/design/src/components/product/fleet-pi/pi/settings-dialog.tsx`) — the settings surface, navigated by `SETTINGS_SECTIONS` from `web/design/src/components/product/fleet-pi/pi/settings-sections.ts`.
- `DEFAULT_FLEET_PANEL_KEYBINDINGS` (`web/app/src/lib/pi/panel-keybindings.ts`) — the configurable panel keybindings consumed by the `usePanelKeybindings` hook; the pattern every keybinding in the product follows (defaults in a matching object, localStorage overrides under `fleet-prime:v1:panel-keybindings`, never hardcoded matches).
- Section components under `web/design/src/components/product/fleet-pi/pi/config-panel/` — `PersonalizationSection`, `ProviderCredentialsSection`, `ModelDefaultsSection`, `ResourcesSection` (with `HarnessRuntimeSection`), `SandboxProviderSection`, plus `shared/` helpers (`provider-credential-fields`, `provider-brand-icon`, `settings-mappers`, `model-patterns`, `provider-metadata`).
- Form hooks `useModelDefaultsForm` and `useResourcesForm` (`web/design/src/components/product/fleet-pi/pi/settings/`).

## How it works

### Right panels

`web/app/src/lib/pi/chat-workspace-shell.tsx` mounts `RightPanelProvider`, supplying chat panel data, workspace tree state, and settings actions; `RightPanelShell` and `ChatWorkspaceLayout` render the desktop `ResizableCanvas` (`web/design/src/components/product/fleet-pi/pi/resizable-canvas.tsx`) and the mobile dialog. The launcher reads panel state from context — no prop threading from the route — and renders `TabsSubtle` items from `RIGHT_PANEL_DEFINITIONS`. Badges are computed per source: resources count from `getResourceGroups`, artifacts count from workspace files under the `artifacts` scope plus session OpenUI blocks plus technical artifacts. Clicking the active tab sets the panel to `null` (closed); `RightPanelTrigger` offers a reopen pill when no panel is open on desktop.

The desktop canvas and the mobile dialog must never fight over the browser top layer: `MobilePanel` watches the `CHAT_PANEL_BREAKPOINT_PX` (960) media query and closes itself without notifying when the desktop canvas takes over (`suppressCloseRef` guards the async `close` event). Breakpoint-synced class strings in `web/design/src/lib/layout-constants.ts` (`DESKTOP_PANEL_ONLY`, `DESKTOP_PANEL_HIDDEN_FLEX`) keep CSS and JS in agreement.

Keyboard access goes through `web/app/src/lib/pi/panel-keybindings.ts`: `usePanelKeybindings` reads defaults from `DEFAULT_FLEET_PANEL_KEYBINDINGS` (`Ctrl/Cmd+Shift+1/2/3` toggle Resources/Workspace/Artifacts, `Escape` closes the panel, `Ctrl/Cmd+Shift+P` focuses the panel, `Ctrl/Cmd+Shift+C` returns focus to chat), merges localStorage overrides, and focuses the composer via the `[data-fleet-chat-focus]` marker. The settings dialog's Keybindings pane documents these and reminds that every shortcut also has a visible control.

```mermaid
graph TD
    SHELL["web/app chat-workspace-shell.tsx"] -->|"provides state"| CTX["RightPanelProvider<br/>chat panel / workspace tree / settings contexts"]
    CTX --> REG["RIGHT_PANEL_REGISTRY<br/>right-panel-registry.tsx"]
    REG -->|"lazy components"| P1["ResourcesPanel"]
    REG --> P2["WorkspacePanel"]
    REG --> P3["ArtifactsPanel"]
    REG --> P4["SessionInsightsPanel"]
    CTX --> L["RightPanelLauncher<br/>TabsSubtle + badges"]
    L -->|"setRightPanel"| CTX
    KB["DEFAULT_FLEET_PANEL_KEYBINDINGS<br/>web/app panel-keybindings.ts"] -->|"usePanelKeybindings"| CTX
    CTX --> CANVAS["ResizableCanvas desktop ≥960px"]
    CTX --> MOBILE["MobilePanel dialog <960px"]
```

### Settings dialog

`SettingsDialog` opens from `web/app` as a lazy chunk, optionally with an `initialTab`. The body is a Base UI `Dialog` containing a `SidebarProvider` nav (desktop) and `DiscreteTabs` (mobile), with a breadcrumb header. Sections are defined in the `SETTINGS_SECTION_REGISTRY` object — `appearance`, `chat`, `sandbox`, `providers`, `llm-models`, `skills`, `pi-harness`, `keybindings`, `sessions`, ordered 10–90 — and resolved through `SETTINGS_SECTIONS` and `isSettingsSectionId`.

State flows through `useSettingsForm`, a thin composer over the per-section hooks. It holds a `ChatPiSettings` draft seeded from `settings.effective`, delegates resource-package rows to `useResourcesForm` and model curation/discovery to `useModelDefaultsForm`, and saves per section via `saveSection` (`saveSettings` from `SettingsActionsContext`, which `web/app` backs with the `/api/chat/settings` route). Model changes commit through `commitModelSettings` with a baseline ref for dirty tracking; saves toast via the `notify` facade. Closing is guarded by `requestCloseSettings`: it returns `wait` while the model list is saving, tries a silent model commit, and otherwise raises the discard prompt — a nested `AlertDialog` under the same `Dialog` root so Base UI tracks nested dialogs for Esc handling.

The Appearance pane writes `UiPreferences` (density, motion) to `document.documentElement` (`data-density`, `reduce-motion` class) and persists them under `fleet-prime:v1:ui-preferences`; the Sessions pane holds only local preferences, since provider credentials, OAuth, models, sandbox configuration, and workspace selection are Fleet Prime/CLI-owned. Provider credentials are managed by `ProviderCredentialsSection` with the OAuth sign-in flow (`use-oauth-login-flow.ts`) and controller (`use-provider-credentials-controller.ts`); `SandboxProviderSection` updates the sandbox provider; `ResourcesSection` (scopes `skills` and `harness`) edits packages, skills, themes, prompts, extensions, and skill-command settings with `HarnessRuntimeSection` for harness options.

## Integration points

- [Web app](packages--web-app) — mounts the provider/shell and supplies `SettingsActionsContext` from `use-chat-workspace-data.ts`.
- [Providers and models](features--providers-and-models) — the provider credentials, OAuth, and model discovery surfaces configured here.
- [OpenUI artifacts](features--openui-artifacts) — the Artifacts panel renders generative-UI blocks and HTML artifacts.
- [Workspace browsing](features--workspace-browsing) — the Workspace panel and artifact file trees.
- [Session presentation](features--session-presentation) — data rendered by the Session insights panel.
- [Web design system](packages--web-design) — the `ui/` primitives (`sidebar`, `dialog`, `field`, `select`, `tabs`) these surfaces compose.
- [Web API](api--web-api) — the HTTP endpoints behind `saveSettings`, provider updates, resources, and the workspace tree.

## Entry points for modification

- Adding a panel: add a definition to `RIGHT_PANEL_REGISTRY` in `web/design/src/components/product/fleet-pi/layout/right-panel-registry.tsx` (order, labels, keywords, test ids, badge/loading sources), wire a lazy component, extend `RightPanelState` in `web/protocol`, and add a keybinding action to `FleetPanelKeybindingAction` with a default in `DEFAULT_FLEET_PANEL_KEYBINDINGS` — never a hardcoded key check.
- Adding a settings section: add an entry to `SETTINGS_SECTION_REGISTRY` in `web/design/src/components/product/fleet-pi/pi/settings-sections.ts`, implement the pane in `web/design/src/components/product/fleet-pi/pi/settings-dialog.tsx` (or extract a section component under `config-panel/sections/`), and map persisted fields in `config-panel/shared/settings-mappers.ts`.
- New user preference: extend `UiPreferences` in `web/design/src/lib/ui-preferences.ts` with a default; the dialog reads/writes it through `updatePreference`.
- Changing save/discard semantics: `useSettingsForm` and `requestCloseSettings` in `web/design/src/components/product/fleet-pi/pi/settings-dialog.tsx` own the draft lifecycle.

## Key source files

| File | Purpose |
| --- | --- |
| `web/design/src/components/product/fleet-pi/layout/right-panel-registry.tsx` | Panel definitions, lazy panel components, badge/loading sources. |
| `web/design/src/components/product/fleet-pi/layout/right-panel-context.tsx` | The three contexts (`ChatPanelData`, `WorkspaceTree`, `SettingsActions`) and `RightPanelProvider`. |
| `web/design/src/components/product/fleet-pi/pi/right-panel-launcher.tsx` | Panel tabs/trigger, badge computation, and the mobile `MobilePanel` dialog. |
| `web/design/src/components/product/fleet-pi/pi/resizable-canvas.tsx` | Desktop resizable panel canvas. |
| `web/design/src/components/product/fleet-pi/pi/settings-dialog.tsx` | Settings dialog shell, `useSettingsForm`, panes, and the discard flow. |
| `web/design/src/components/product/fleet-pi/pi/settings-sections.ts` | `SETTINGS_SECTION_REGISTRY` and section id/type helpers. |
| `web/design/src/components/product/fleet-pi/pi/config-panel/sections/provider-credentials-section.tsx` | Provider credentials, OAuth sign-in, remove/update flows. |
| `web/design/src/components/product/fleet-pi/pi/config-panel/sections/model-defaults-section.tsx` | Model curation, discovery, and defaults. |
| `web/design/src/components/product/fleet-pi/pi/settings/use-model-defaults-form.ts` | Model slice of the settings form (filter, discovery, commit/baseline). |
| `web/design/src/components/product/fleet-pi/pi/settings/use-resources-form.ts` | Resource package rows and resource draft reconciliation. |
| `web/design/src/lib/ui-preferences.ts` | `UiPreferences` type, defaults, storage key, and reader. |
| `web/app/src/lib/pi/panel-keybindings.ts` | `DEFAULT_FLEET_PANEL_KEYBINDINGS` and the `usePanelKeybindings` hook. |
