# Slash commands

Active contributors: Zachary BENSALEM

## Purpose

Fleet keeps command routing split between local UI actions and commands that
must run inside the Prime Agent session. The split lets the browser open a
panel or settings tab without a model turn, while preserving TUI-compatible
session commands on the server.

## Local actions

`web/app/src/lib/pi/slash-commands.ts` defines command metadata and argument
parsing. `web/app/src/lib/pi/use-local-slash-actions.ts` handles commands such
as panel navigation, settings, model/effort selection, workspace, artifacts,
resources, and session views. The command palette is rendered by
`web/design/src/components/product/fleet-pi/chat-command-palette.tsx`.

## Server commands

`web/server/src/session-commands.ts` recognizes backend commands including
`/compact`, `/refine`, `/goal`, and `/autonomous`. The remaining command
surface, including `/session`, `/name`, `/context`, `/system-prompt`,
`/export`, `/reload`, `/tree`, `/fork`, and `/clone`, is handled by
`web/server/src/handlers/chat-command.ts` and `PrimeBridge`.

The chat handler marks a backend command as `requestKind:
"session-command"` and waits for the session to become idle before sending a
synthetic local completion with updated presentation.

```mermaid
graph LR
    Input["Composer / command palette"] --> Resolve["slash-commands"]
    Resolve --> Local["local UI action"]
    Resolve --> API["POST /api/chat/command"]
    API --> Bridge["PrimeBridge session command"]
    Bridge --> Runtime["Prime Agent connection"]
```

## Entry points for modification

Add commands to the metadata and local resolver only when they do not need
runtime execution. Add a server command in
`web/server/src/session-commands.ts` or `chat-command.ts` and cover the
resulting stream/presentation behavior. Keep command names and argument hints
consistent between the palette and server catalog.

## Key source files

| File | Purpose |
| --- | --- |
| `web/app/src/lib/pi/slash-commands.ts` | Command metadata and parsing |
| `web/app/src/lib/pi/use-local-slash-actions.ts` | Browser-only actions |
| `web/design/src/components/product/fleet-pi/chat-command-palette.tsx` | Palette UI |
| `web/server/src/session-commands.ts` | Backend command recognition |
| `web/server/src/handlers/chat-command.ts` | Command endpoint |
| `web/server/src/prime-bridge.ts` | Runtime command operations |
| `web/server/src/handlers/chat-commands.ts` | Command catalog endpoint |

See [plans and queue](features--plans-and-queue) for `/refine` and queue behavior.
