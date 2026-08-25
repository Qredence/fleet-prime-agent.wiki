# coding-agent interactive mode

Active contributors: Mario Zechner, kt, Armin Ronacher

## Purpose

The terminal UI (TUI) run mode: full-screen editor, streaming transcript, overlays,
slash commands, and extension widgets rendered with `@earendil-works/pi-tui`. It is
the reference implementation of every `ExtensionUIContext` capability.

## Directory layout

```
packages/coding-agent/src/modes/interactive/
├── interactive-mode.ts             # InteractiveMode class (~10k lines): TUI wiring, overlays, input
├── interactive-mode-services.ts    # createInteractiveModeUiServices / LocalSessionHost factories
├── agent-activity.ts               # activity feed rendering for background work
├── auth-flows.ts                   # provider login/OAuth dialogs
├── onboarding.ts / feature-hints.ts / resume-hint.ts
├── queue-selection.ts / prompt-stash-state.ts / heartbeat-scope.ts
├── image-markers.ts
├── components/
│   ├── index.ts                    # public component exports (also re-exported by src/index.ts)
│   ├── editor.ts / custom-editor.ts
│   ├── user-message.ts / assistant-message.ts / agent-message-component.ts
│   ├── tool-execution.ts / bash-execution.ts
│   ├── settings-selector / model-selector / theme-selector / oauth-selector ...
│   ├── keybinding-hints.ts / visual-truncate.ts
│   └── ... (branch summaries, compaction, tree selector, extensions)
├── theme/
│   ├── theme.ts                    # Theme + initTheme + code highlight helpers
│   ├── dark.json / light.json / prime.json   # theme definitions (prime = fleet brand)
│   └── theme-schema.json
└── assets/                         # logo images copied into dist builds
packages/coding-agent/src/themes/
└── prime-logo.ts                   # ASCII logo art
```

## Key abstractions

| Abstraction | File | Role |
|---|---|---|
| `InteractiveMode` | `packages/coding-agent/src/modes/interactive/interactive-mode.ts` | Owns `TUI`, `ProcessTerminal`, editor, transcript container, overlay stack |
| `createInteractiveModeUiServices` | `packages/coding-agent/src/modes/interactive/interactive-mode-services.ts` | Builds `ExtensionUIContext` over real TUI dialogs; daemon variant forwards instead |
| `Theme` / `initTheme` | `packages/coding-agent/src/modes/interactive/theme/theme.ts` | JSON-loaded palettes (`prime`, dark, light), markdown + code-highlight themes |
| `KeybindingsManager` | `packages/coding-agent/src/core/keybindings.ts` | Merges `TUI_KEYBINDINGS` from pi-tui with app bindings from `keybindings.json`; exposes `DEFAULT_APP_KEYBINDINGS` |
| Components | `packages/coding-agent/src/modes/interactive/components/` | Reusable pi-tui components exported to extensions (`renderDiff`, selectors, loaders) |

## How it works

1. `main()` chooses the mode after building session services; interactive mode receives
   the `AgentSessionRuntime` plus services, constructs `ProcessTerminal` + `TUI`
   from `@earendil-works/pi-tui`, and installs keybindings via
   `setKeybindings`.
2. The editor feeds prompts to `AgentSession.prompt()`; streaming events append
   message components into a virtualized transcript container, with expandable tool
   output (`app.tools.expand`) and thinking toggles.
3. Slash commands parse through `packages/coding-agent/src/core/slash-commands.ts`;
   built-ins (model, theme, settings, export, compact...) are handled in-mode while
   extension-registered commands route through `ExtensionRunner`.
4. Overlays (model picker, settings tabs, tree/fork navigation, agents view entry)
   push components onto the TUI overlay stack; `ExtensionUIContext.select/confirm/input`
   render the corresponding dialogs.
5. Keybindings: defaults live in code (`DEFAULT_APP_KEYBINDINGS`,
   `DEFAULT_EDITOR_KEYBINDINGS`) and users override them in `keybindings.json`;
   matching uses configurable ids (`matchesKey` against binding definitions), never
   hardcoded chords. Extension shortcuts may not shadow reserved ids like
   `app.interrupt` or `tui.input.submit`.
6. Themes load at startup based on settings; custom themes must validate against
   `packages/coding-agent/src/modes/interactive/theme/theme-schema.json`.

```mermaid
graph TD
    Main["main.ts mode selection"] --> IM["InteractiveMode"]
    IM --> TUI["pi-tui TUI + ProcessTerminal"]
    IM --> Editor["editor component"]
    Editor -->|"prompt"| AS["AgentSession"]
    AS -->|"AgentSessionEvent"| Render["transcript components"]
    IM --> Overlay["overlay stack: model/settings/tree"]
    Ext["ExtensionRunner"] -->|"widgets + dialogs"| Overlay
    KB["KeybindingsManager DEFAULT_*_KEYBINDINGS"] --> IM
    Theme["theme.json prime/dark/light"] --> Render
```

## Integration points

- Rendering primitives come from [`packages/tui`](packages--tui); provider streams
  from [`packages/ai`](packages--ai).
- The daemon-aware variant attaches through `DaemonAgentConnection` so multiple CLI
  clients share one session — see [coding-agent daemon](packages--coding-agent--daemon).
- Fleet does not use this mode; its equivalent dialog/widget handling lives in
  `web/server/src/prime-bridge.ts` ([packages/web-server](packages--web-server)).

## Entry points for modification

Vendored — upstream only. TUI behavior changes belong upstream in
`packages/coding-agent/src/modes/interactive/`; new default keybindings must extend
the `AppKeybindings` map in `packages/coding-agent/src/core/keybindings.ts` rather
than hardcoding keys.

## Key source files

| File | Contents |
|---|---|
| `packages/coding-agent/src/modes/interactive/interactive-mode.ts` | Mode core (~10k lines) |
| `packages/coding-agent/src/modes/interactive/interactive-mode-services.ts` | UI service factories reused by SDK embedding |
| `packages/coding-agent/src/modes/interactive/theme/theme.ts` | Theme engine |
| `packages/coding-agent/src/modes/interactive/theme/prime.json` | Fleet-branded palette |
| `packages/coding-agent/src/core/keybindings.ts` | App/editor keybinding registry (~400 lines) |
| `packages/coding-agent/src/modes/interactive/components/index.ts` | Component exports for extensions |
