# TUI

Active contributors: Mario Zechner, kt, Sviatoslav Abakumov

`packages/tui` (npm name `@earendil-works/pi-tui`) is a terminal UI toolkit built around one idea: components render themselves to arrays of ANSI strings, and a renderer diffs those lines against the previous frame so only changed rows are written. No React, no flexbox — just `Component` implementations and a frame differ.

## Purpose

- Efficient streaming UIs: token deltas re-render one message without repainting scrollback.
- A small component set (editor, markdown, select lists) rich enough for coding-agent's interactive mode.
- Terminal feature detection done once: Kitty keyboard protocol, Kitty/iTerm2 images, SGR mouse, background color queries.

## Directory layout

```
packages/tui/
├── src/
│   ├── tui.ts             # TUI class, Component/Container, overlays, the inline differ
│   ├── fullscreen.ts      # Alternate-screen viewport with dock and row-diffed frames
│   ├── terminal.ts        # ProcessTerminal: raw mode, alt screen, kitty protocol handshake
│   ├── keys.ts            # Key parsing incl. Kitty keyboard protocol
│   ├── keybindings.ts     # TUI_KEYBINDINGS definitions + global manager
│   ├── mouse.ts           # SGR mouse sequences
│   ├── stdin-buffer.ts    # Chunked stdin decoding
│   ├── autocomplete.ts    # Autocomplete providers / slash commands
│   ├── fuzzy.ts           # Fuzzy matching used by pickers
│   ├── markdown.ts        # marked-based Markdown component
│   ├── editor-component.ts, undo-stack.ts, kill-ring.ts   # Editor support
│   ├── latex.ts           # LaTeX-to-Unicode for chat text
│   ├── terminal-image.ts  # Kitty/iTerm2 image protocols + dimension sniffing
│   ├── terminal-colors.ts # Background detection, color blending
│   ├── render-cache.ts    # Versioned render cache helper
│   └── components/        # box, text, truncated-text, input, loader, cancellable-loader,
│                          # select-list, settings-list, spacer, image, markdown, editor
└── package.json           # Deps: chalk, marked, mime-types; optional koffi
```

## Key abstractions

| Type | File | Role |
| --- | --- | --- |
| `Component` | `packages/tui/src/tui.ts` | `render(width): string[]`, optional `handleInput(data)`, `invalidate()`, optional selection regions |
| `Container` / `TUI` | `packages/tui/src/tui.ts` | Child composition; `TUI extends Container` and owns rendering, focus, overlays, input routing |
| `Focusable` | `packages/tui/src/tui.ts` | Components emitting `CURSOR_MARKER` so the hardware cursor lands inside them for IME popups |
| `OverlayOptions` / `showOverlay()` | `packages/tui/src/tui.ts` | Modal overlays with anchor/percentage positioning, focus capture, visibility predicates |
| `FullscreenViewport` | `packages/tui/src/fullscreen.ts` | Alt-screen transcript window plus pinned dock |
| `Terminal` / `ProcessTerminal` | `packages/tui/src/terminal.ts` | Raw mode, alt screen enter/exit, Kitty protocol enable, write plumbing |
| `Editor` | `packages/tui/src/components/editor.ts` | Multiline input: syntax highlighting hooks, paste/image markers as atomic segments, autocomplete, undo stack, kill ring |
| `Markdown` | `packages/tui/src/components/markdown.ts` | Renders markdown via `marked` with theme-aware styling and table-cell selection metadata |
| `SelectList` / `SettingsList` | `packages/tui/src/components/select-list.ts`, `settings-list.ts` | Keyboard-navigable pickers with themes |
| `TUI_KEYBINDINGS` / `KeybindingsManager` | `packages/tui/src/keybindings.ts` | Named bindings (`tui.editor.cursorUp`, `tui.select.confirm`, ...) with defaults and scopes |

## How it works

### Differential rendering

The header comment says it plainly: "Minimal TUI implementation with differential rendering". In inline mode, each render pass:

1. Asks every child (and any visible overlay) to `render(width)` into lines.
2. Compares against `previousLines`, finds first/last changed indices, and emits cursor-movement plus row writes only for that span. Pure appends skip straight to the end of prior content; shrinks clear trailing rows (`clearOnShrink`); height changes or viewport hazards trigger bounded full repaints.
3. Wraps output in synchronized-update escapes (`\x1b[?2026h/l`) to avoid tearing, tracks `maxLinesRendered` as the working area, and special-cases Kitty image rows (images span multiple physical rows, so edits expand the diff range or delete image planes explicitly).
4. Coalesces requests through `requestRender()` with a ~16 ms minimum interval.

In fullscreen mode (`enterFullscreen`), `FullscreenViewport` paints fixed frames with absolute addressing and diffs row-by-row; scroll position is application state rather than terminal scrollback, and the inline differ's bookkeeping is frozen until exit. Mouse wheel scrolls by three lines; text selection in the viewport supports table-cell regions and OSC 52 copy via an `onCopy` hook.

### Input handling

`ProcessTerminal` enables raw mode, negotiates the Kitty keyboard protocol (progressive enhancement push/pop), and feeds bytes through `stdin-buffer.ts`. `keys.ts` parses escape sequences into `KeyId`s (including release/repeat events under Kitty), and `keybindings.ts` matches them against named definitions. Input flows to the focused component's `handleInput`; unhandled keys go through registered input listeners. The `Editor` interprets bindings for cursor motion, deletion, yank/kill-ring, undo (`undo-stack.ts`), newline vs submit, tab autocomplete, and treats `[paste #N]` / `[image #N]` markers as atomic segments via a custom `Intl.Segmenter` wrapper.

### Themes

The toolkit itself stays color-neutral: components take per-component theme objects (`EditorTheme`, `MarkdownTheme`, `SelectListTheme`) of coloring callbacks, and `terminal-colors.ts` queries default terminal foreground/background (OSC 10/11) and blends colors for adaptive rendering. Concrete themes live in the consumer — coding-agent defines dark/light JSON themes under `packages/coding-agent/src/themes/` validated against `theme-schema.json`, loads custom user themes from disk, and adapts when the terminal reports a light background.

## How coding-agent composes it

Interactive mode (`packages/coding-agent/src/modes/interactive/interactive-mode.ts`) constructs `new TUI(new ProcessTerminal(), ...)` and assembles:

- An `Editor` dock with autocomplete providers (slash commands, file paths) from `autocomplete.ts`.
- Transcript containers whose message components subclass the toolkit's `Text`/`Markdown`/`Box` primitives (see `modes/interactive/components/agent-message.ts` and friends).
- Overlays for model/settings/team pickers built on `SelectList` + `fuzzyFilter`.
- Fullscreen mode toggled at runtime, sharing the same components.
- App-level keybinding overrides merged via `setKeybindings` from `packages/coding-agent/src/core/keybindings.ts`.

Tool renderers (`packages/coding-agent/src/core/tools/*.ts`, e.g. `bash.ts`, `edit.ts`) implement `Component` directly, which is also how tool cards get rendered in exports.

## Integration points

- **`packages/coding-agent`** is the only in-repo consumer; the web stack does not use it (the browser renders protocol frames instead).
- Extensions receive `Component` types through bundled module re-exports, letting them add custom UI to the transcript.

## Key source files

| File | Purpose |
| --- | --- |
| `packages/tui/src/tui.ts` | Renderer core, overlays, focus, input routing |
| `packages/tui/src/fullscreen.ts` | Alt-screen viewport, selection, scrolling |
| `packages/tui/src/terminal.ts` | Process terminal abstraction, Kitty negotiation |
| `packages/tui/src/components/editor.ts` | The input editor (~2,400 lines) |
| `packages/tui/src/keybindings.ts` | Binding definitions and global manager |
| `packages/tui/src/components/markdown.ts` | Chat markdown rendering |

## Related pages

- [Coding agent](packages--coding-agent) — interactive mode that hosts this toolkit
- [Agent core](packages--agent) — events the transcript renders
- [Architecture](overview--architecture)
