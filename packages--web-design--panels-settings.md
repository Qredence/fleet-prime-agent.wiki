# Panels and settings

Active contributors: Zachary BENSALEM

## Purpose

The right side of the Fleet chat workspace hosts four panels (Resources, Workspace, Artifacts, Session insights), a launcher tab strip in the header, and the settings dialog. All of it lives in `web/design/src/components/fleet-pi/` and is driven by one registry plus three React contexts, so panels do not need prop threading from the route. This page covers that system's mechanics; panel UX is described in [session presentation](features--session-presentation).

## Directory layout

```
src/components/fleet-pi/
  layout/
    chat-workspace-layout.tsx   header + chat column + panel grid shell
    chat-header.tsx             logo, account menu, session controls, panel launcher slot
    right-panel-context.tsx     RightPanelProvider + three narrowed contexts
    right-panel-registry.tsx    RIGHT_PANEL_REGISTRY: the four panel definitions
    right-panel-shell.tsx       renders the active panel (desktop + mobile)
  pi/
    right-panel-launcher.tsx    header tab strip + MobilePanel bottom sheet
    resizable-canvas.tsx        animated, resizable desktop panel container
    workspace-panel.tsx         file tree + file preview
    artifacts-panel.tsx         OpenUI / technical / generative-UI artifact rows
    artifacts-utils.ts          session OpenUI block collection, artifact scope path
    prime-agent-artifacts.ts    artifact diff + run derivation helpers
    resources-panel.tsx         resource groups listing
    session-insights-panel.tsx  deriveSessionInsights + detail lists
    settings-dialog.tsx         settings dialog shell (sidebar + pane + discard flow)
    settings-sections.ts        SETTINGS_SECTIONS registry (9 sections)
    settings/                   form hooks (use-model-defaults-form, use-resources-form)
    config-panel/sections/      per-section UI (personalization, providers, models, resources, sandbox, harness)
    config-panel/shared/        settings mappers, provider metadata/brand icons, credential fields
    open-project-folder-dialog.tsx
    shared.tsx                  resource grouping, workspace node helpers
    skeleton-loaders.tsx
```

## How it works

### Panel identity

Panel ids are protocol-owned: `RightPanelIdSchema` in `web/protocol/src/fleet-contract.ts` is `z.enum(["resources", "workspace", "artifacts", "session-insights"])`, and `RightPanelState` is `RightPanelId | null`. The design package re-exports the union as `RightPanel` from `lib/canvas-utils.ts`, which also owns panel width persistence (`fleet-prime:v1:right-panel-width`, clamped between 320px and 50% of the viewport via `RESOURCE_CANVAS_VIEWPORT_RATIO`).

### The registry

`RIGHT_PANEL_REGISTRY` in `right-panel-registry.tsx` maps each panel id to a definition:

| Panel | Content component | Loading/refresh |
| --- | --- | --- |
| `session-insights` | `SessionInsightsPanel` | never loading, no refresh |
| `resources` | `ResourcesPanelContent` | `resourcesLoading` / `refreshResources` |
| `workspace` | `WorkspacePanelContent` | `workspaceLoading` / `refreshWorkspace` |
| `artifacts` | `ArtifactsPanelContent` | workspace loading / refresh (artifacts derive from the tree + session) |

Each definition carries `title`, `icon`, desktop and mobile `data-testid`s, `getLoading(props)`, `getOnRefresh(props)`, and `render(props)`. All render functions receive the same flat `RightPanelContentProps` surface (roughly 40 fields: messages, presentation, artifactRuns, queue, settings data and save callbacks, workspace tree and file loader, provider/model lists, theme preference). The web app builds one object satisfying that surface and hands it to the provider.

### Contexts and the shell

`RightPanelProvider` splits `RightPanelContentProps` into three React contexts to avoid over-subscription:

- `ChatPanelDataContext` — chat state, presentation, artifacts, queue, plus `rightPanel` and `setRightPanel` (panel selection lives here, so the launcher and shell read it without prop threading).
- `WorkspaceTreeContext` — workspace tree, file loader, selected path.
- `SettingsActionsContext` — settings data, save callback, provider/model operations.

Narrowed hooks (`useChatPanelDataContext`, `useWorkspaceTreeContext`, `useSettingsActionsContext`) throw outside the provider; `useRightPanelContext` is a merged compatibility shim.

`RightPanelShell` reads the active panel, resolves its definition via `getRightPanelDefinition`, and renders it twice: inside `ResizableCanvas` (desktop, animated slide-in, resize handle wired to `onResizeStart`) and inside `MobilePanel` (a `<dialog>` bottom sheet below the 960px breakpoint from `layout-constants.ts`). `MobilePanel` keeps itself out of the browser top layer on desktop so it cannot intercept clicks on the header.

```mermaid
graph TD
    App[web/app route + use-chat-workspace-data] -->|RightPanelContentProps| Provider[RightPanelProvider]
    Provider --> Ctx1[ChatPanelDataContext]
    Provider --> Ctx2[WorkspaceTreeContext]
    Provider --> Ctx3[SettingsActionsContext]
    Ctx1 --> Launcher[RightPanelLauncher tab strip]
    Ctx1 --> Shell[RightPanelShell]
    Shell --> Registry[getRightPanelDefinition]
    Registry --> Canvas[ResizableCanvas desktop]
    Registry --> Mobile[MobilePanel below 960px]
```

### Launcher and panels

`RightPanelLauncher` renders four `TabsSubtle` pills in the header with computed badges: Resources shows the count from `getResourceGroups`, Artifacts sums workspace files under the artifacts scope plus generative-UI session blocks (`collectSessionOpenUIBlocks`) plus technical artifacts from `artifactRuns`. Selecting the active panel again closes it (`setRightPanel(null)`).

Panel internals worth knowing:

- `WorkspacePanelContent` renders the tree with `motion/file-tree.tsx` and previews files through `loadWorkspaceFile`; path selection flows through `setSelectedWorkspacePath`. `lib/workspace-path-nav.ts` normalizes tool paths into `agent-workspace/...` targets and routes `agent-workspace/artifacts/...` to the artifacts panel.
- `ArtifactsPanelContent` mixes three sources: OpenUI HTML artifacts (rendered with the CSP iframe from the [OpenUI system](packages--web-design--openui)), technical artifacts from `prime-agent-artifacts.ts` (diffs via `primeAgentArtifactDiff`, source + output sections), and generative-UI blocks collected from session messages. UX covered in [session presentation](features--session-presentation).
- `SessionInsightsPanel` computes `SessionInsights` with the pure `deriveSessionInsights`: message counts, bash command count from `presentation.userBash`, IPython cell count from artifacts, RLM child status histogram, refinement success/failure, queued steering/follow-ups, goal, and artifact count. The derivation is unit-tested from the app package (`web/app/src/lib/pi/session-insights-panel.test.tsx`).

### Settings dialog

`SettingsDialog` is a `Dialog` with a fixed sidebar + pane layout. Sections come from `SETTINGS_SECTIONS` in `settings-sections.ts` (appearance, chat, sandbox, providers, llm-models, skills, pi-harness, keybindings, sessions; `isSettingsSectionId` guards deep links). State handling:

- `useSettingsForm` composes per-section form hooks (`useModelDefaultsForm`, `useResourcesForm`) over one dialog-level draft (`ChatPiSettings`), synced from `settings.effective` only when there are no unsaved changes.
- Saves go through `saveSettings(ChatPiSettingsUpdate)` from `SettingsActionsContext`; the models section commits through `commitModelSettings` with a silent mode for close-time auto-save.
- Closing with dirty state runs `requestCloseSettings`: it waits while a model save is in flight, prompts a discard dialog for dirty resources, auto-commits dirty models silently, then closes. The discard dialog is nested under the settings dialog root so Base UI tracks Esc correctly.
- Appearance preferences (`UiPreferences` from `lib/ui-preferences.ts`) are written to `fleet-prime:v1:ui-preferences` immediately and applied via `document.documentElement.dataset.density` and a `reduce-motion` class.
- Provider sections (`config-panel/sections/provider-credentials-*`, `provider-oauth-sign-in.tsx`, `use-oauth-login-flow.ts`) handle API-key and OAuth credentials through the context callbacks (`onUpdateProvider`, `onRemoveProvider`, `onOAuthLogin`).

The dialog reads everything from the three contexts; it takes only `open`, `onOpenChange`, and an optional `initialTab` from the app.

## Key abstractions

| Abstraction | File | Notes |
| --- | --- | --- |
| `RightPanelContentProps` | `fleet-pi/layout/right-panel-registry.tsx` | single flat data surface all panels receive |
| `RIGHT_PANEL_REGISTRY` | `fleet-pi/layout/right-panel-registry.tsx` | id → title/icon/loading/refresh/render |
| `RightPanelProvider` + 3 contexts | `fleet-pi/layout/right-panel-context.tsx` | split contexts, panel selection included |
| `RightPanelShell` | `fleet-pi/layout/right-panel-shell.tsx` | desktop canvas + mobile dialog for the active panel |
| `RightPanelLauncher` / `MobilePanel` | `fleet-pi/pi/right-panel-launcher.tsx` | header tab strip with badges; bottom sheet under 960px |
| `ResizableCanvas` | `fleet-pi/pi/resizable-canvas.tsx` | animated aside with resize handle |
| `deriveSessionInsights` | `fleet-pi/pi/session-insights-panel.tsx` | pure insights computation |
| `SETTINGS_SECTIONS` | `fleet-pi/pi/settings-sections.ts` | section registry for the settings sidebar |
| `useSettingsForm` | `fleet-pi/pi/settings-dialog.tsx` | draft + per-section form orchestration |

## Integration points

- `web/app/src/routes/index.tsx` mounts `RightPanelProvider`, `ChatWorkspaceLayout` (header slots + panel), `RightPanelShell`, and `SettingsDialog`; `web/app/src/lib/pi/use-chat-workspace-data.ts` and `use-right-panel-context-value.ts` assemble the data.
- Panel ids and the `fleet.open_panel` action schema live in `web/protocol/src/fleet-contract.ts`; OpenUI `PanelAction` components emit that action, and the app decodes it to open panels. See [OpenUI](packages--web-design--openui).
- Artifacts data comes from `presentation.artifactRuns` and `messages`, both protocol types (`PrimeAgentSessionPresentation`, `ChatMessage`).
- Workspace tree/file loading goes through app hooks calling `/api/workspace` handlers; see [web server](packages--web-server).

## Entry points for modification

- **Add a fifth panel**: extend `RightPanelIdSchema` in `web/protocol/src/fleet-contract.ts` (protocol change, requires the adapter contract review), add a `RIGHT_PANEL_REGISTRY` entry, add a launcher tab in `right-panel-launcher.tsx`, and supply any new data fields through `RightPanelContentProps`.
- **Add a settings section**: append to `SETTINGS_SECTIONS` and render it in `SettingsDialogPaneContent`; form state belongs in a `settings/use-*` hook if it needs draft tracking.
- **Change panel sizing**: `lib/canvas-utils.ts` (min/max, storage key) and `lib/layout-constants.ts` (breakpoint, viewport ratio).
- **Change badge counts**: `RightPanelLauncher` computes them from `getResourceGroups`, `collectSessionOpenUIBlocks`, and `artifactRuns`.

## Key source files

| File | Role |
| --- | --- |
| `web/design/src/components/fleet-pi/layout/right-panel-registry.tsx` | panel definitions + content props surface |
| `web/design/src/components/fleet-pi/layout/right-panel-context.tsx` | provider + narrowed contexts |
| `web/design/src/components/fleet-pi/layout/right-panel-shell.tsx` | active panel renderer |
| `web/design/src/components/fleet-pi/layout/chat-workspace-layout.tsx` | workspace grid shell |
| `web/design/src/components/fleet-pi/pi/right-panel-launcher.tsx` | launcher tabs + mobile panel |
| `web/design/src/components/fleet-pi/pi/resizable-canvas.tsx` | desktop panel container |
| `web/design/src/components/fleet-pi/pi/session-insights-panel.tsx` | insights derivation |
| `web/design/src/components/fleet-pi/pi/settings-dialog.tsx` | settings shell + save/discard flow |
| `web/design/src/components/fleet-pi/pi/settings-sections.ts` | section registry |
| `web/design/src/lib/canvas-utils.ts` | panel width + theme persistence |
| `web/design/src/lib/ui-preferences.ts` | UI preference storage |
| `web/protocol/src/fleet-contract.ts` | panel ids, open-panel action schema |

## Related

- [Web design](packages--web-design) — package overview
- [Session presentation](features--session-presentation) — panel UX (insights, artifacts)
- [OpenUI component system](packages--web-design--openui) — artifacts and PanelAction
- [Web app](packages--web-app) — the host that assembles panel data
