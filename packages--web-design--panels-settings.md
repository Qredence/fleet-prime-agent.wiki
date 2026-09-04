# Panels and settings

**Active contributors:** Zachary BENSALEM

Every non-chat surface of the Fleet UI lives in `web/design`: the right-panel
system, its launcher and tabs, and the settings dialog. The panel data comes
from [web app](packages--web-app); API and runtime behavior are described
in [web API](api--web-api) and [providers and models](features--providers-and-models).

![Fleet Prime web app — command palette opening the right panels](../../images/web-app-command-palette.png)

## Key abstractions

- `RIGHT_PANEL_REGISTRY` and `RIGHT_PANEL_DEFINITIONS` in
  `web/design/src/components/product/fleet-pi/layout/right-panel-registry.tsx`
  define six panels: `resources`, `workspace`, `artifacts`, `repl`,
  `subagents`, and `session-insights`.
- `RightPanelLauncher`, `RightPanelTabsFromContext`, and `MobilePanel` in
  `web/design/src/components/product/fleet-pi/pi/right-panel-launcher.tsx`
  render the desktop launcher, reopen trigger, and mobile dialog.
- `RightPanelProvider` and its contexts in
  `web/design/src/components/product/fleet-pi/layout/right-panel-context.tsx`
  carry chat, workspace, and settings actions without prop threading.
- `SettingsDialog` in
  `web/design/src/components/product/fleet-pi/pi/settings-dialog.tsx`
  owns section navigation, draft state, saves, and discard handling.
- `DEFAULT_FLEET_PANEL_KEYBINDINGS` in
  `web/app/src/lib/pi/panel-keybindings.ts` defines configurable panel
  shortcuts and local-storage overrides.

## Right panels

| Order | Panel | Main component | Launcher |
| ---: | --- | --- | --- |
| 0 | Resources | `web/design/src/components/product/fleet-pi/pi/resources-panel.tsx` | Visible |
| 1 | Workspace | `web/design/src/components/product/fleet-pi/pi/workspace-panel.tsx` | Visible |
| 2 | Artifacts | `web/design/src/components/product/fleet-pi/pi/artifacts-panel.tsx` | Visible |
| 3 | REPL | `web/design/src/components/product/fleet-pi/pi/repl-panel.tsx` | Visible |
| 4 | Subagents | `web/design/src/components/product/fleet-pi/pi/subagents-panel.tsx` | Hidden from normal launcher |
| 5 | Session insights | `web/design/src/components/product/fleet-pi/pi/session-insights-panel.tsx` | Visible |

Each definition carries labels, command-palette keywords, icons, test ids,
optional badge sources, lazy component loading, and refresh behavior. The
desktop canvas is used at the panel breakpoint; the mobile implementation is
a dialog that closes when the desktop canvas takes over.

```mermaid
graph TD
    SHELL["web/app chat-workspace-shell.tsx"] --> CTX["RightPanelProvider"]
    CTX --> REG["RIGHT_PANEL_REGISTRY"]
    REG --> R["Resources"]
    REG --> W["Workspace"]
    REG --> A["Artifacts"]
    REG --> REPL["REPL"]
    REG --> SUB["Subagents"]
    REG --> I["Session insights"]
    CTX --> DESKTOP["Resizable desktop canvas"]
    CTX --> MOBILE["Mobile dialog"]
```

Panel keybindings are read through `usePanelKeybindings`, merged with
`fleet-prime:v1:panel-keybindings`, and paired with visible controls. New
shortcuts should extend the action map rather than checking a key directly.

## Settings

`SETTINGS_SECTION_REGISTRY` in
`web/design/src/components/product/fleet-pi/pi/settings-sections.ts` defines
the settings sections: appearance, chat, sandbox, providers, LLM models,
skills, Pi harness, keybindings, and sessions.

`SettingsDialog` composes section-specific hooks. Provider credentials and
OAuth use the provider controller and login flow; model defaults use
`useModelDefaultsForm`; resource paths use `useResourcesForm`. Saves call the
`SettingsActionsContext` supplied by `web/app`, which writes through
`PATCH /api/chat/settings`. Appearance and session UI preferences are local
browser state. The nested discard dialog is kept under the same dialog root
so Escape handling remains consistent.

## Integration points

- [Web app](packages--web-app) mounts the shell and supplies panel data.
- [Providers and models](features--providers-and-models) describes
  the provider and model state configured here.
- [OpenUI artifacts](features--openui-artifacts) describes content
  shown in the Artifacts and REPL panels.
- [Workspace browsing](features--workspace-browsing) describes the
  Workspace panel.
- [Session presentation](features--session-presentation) describes
  data shown by Session insights and Subagents.
- [Web API](api--web-api) lists the routes behind settings and panel
  refreshes.

## Entry points for modification

Add a panel to `RIGHT_PANEL_REGISTRY`, its lazy component, and its protocol
state. Add a keybinding action and default in
`web/app/src/lib/pi/panel-keybindings.ts`. Add a settings section to
`SETTINGS_SECTION_REGISTRY`, then connect its draft and save behavior through
the existing section hooks. Run the design rendering and registry checks after
changing registry structure.

## Key source files

| File | Purpose |
| --- | --- |
| `web/design/src/components/product/fleet-pi/layout/right-panel-registry.tsx` | Panel definitions and lazy loading |
| `web/design/src/components/product/fleet-pi/layout/right-panel-context.tsx` | Panel data and action contexts |
| `web/design/src/components/product/fleet-pi/pi/right-panel-launcher.tsx` | Desktop/mobile launcher and badges |
| `web/design/src/components/product/fleet-pi/pi/resizable-canvas.tsx` | Desktop panel canvas |
| `web/design/src/components/product/fleet-pi/pi/settings-dialog.tsx` | Settings shell and draft lifecycle |
| `web/design/src/components/product/fleet-pi/pi/settings-sections.ts` | Settings registry |
| `web/design/src/components/product/fleet-pi/pi/settings/use-model-defaults-form.ts` | Model settings draft and commit |
| `web/design/src/components/product/fleet-pi/pi/settings/use-resources-form.ts` | Resource settings draft |
| `web/app/src/lib/pi/panel-keybindings.ts` | Configurable panel shortcuts |
