# Slash commands

**Active contributors:** Zachary BENSALEM

## User story

Typing `/` in the composer drops a filtered menu of commands — built-ins like `/model` and `/fork`, skills and prompts as `/skill:name`-style entries, and extension commands. Some commands act instantly (`/new` starts a session, `/settings` opens the dialog), some print a result into the conversation (`/context` shows token usage, `/tree` renders the branch tree), and four of them — `/compact`, `/refine`, `/goal`, `/autonomous` — are sent to the agent itself and executed by the engine, with the outcome echoed back as a message. TUI-only commands such as `/quit` politely explain that they do not apply to the web.

## How it works

**Palette.** The menu is `InputSuggestionsOverlay` inside `web/design/src/components/registry/beui/agents/input-bar.tsx`: the regex `/^\/([^\s/]*)$/` turns the composer text into a query, filters the `slashCommands` list by id/label/value, and handles ArrowUp/ArrowDown, Escape (dismiss), and Enter/Tab (select). Selecting an item either inserts its value (e.g. seeding `/fork ` with its argument hint) or consumes it when the app handles it immediately. The list itself comes from `buildSlashCommands` (`web/app/src/lib/pi/slash-commands.ts`): the client's `WEB_BUILTIN_SLASH_COMMANDS` table first, then the server catalog from `GET /api/chat/commands` (builtins, `skill:*` commands when `enableSkillCommands` is on, prompts, and extension commands), then active skills/prompts from the resources endpoint — API results never replace built-ins. A separate `ChatCommandPalette` (`web/design/src/components/product/fleet-pi/chat-command-palette.tsx`, the Cmd+K dialog) covers sessions, panels, and theme, and is not part of the slash system:

![Fleet Prime web app — Cmd+K command palette (sessions, panels, theme)](images/web-app-command-palette.png)

**Dispatch.** On submit, `handleLocalSlashSubmit` (`web/app/src/lib/pi/use-local-slash-actions.ts`) parses the input with `parseSlashInput`, normalizes aliases server-style (`clear`→`new`, `usage`→`context`, `thinking`→`effort`, `rename`→`name`, `side`→`btw`), and calls `resolveLocalSlashAction`. Three outcomes:

- *UI-side actions* resolve without any server call: model/effort pickers (`/model`, `/effort`, `/scoped-models`), settings tabs (`/settings`, `/config`, `/login`, `/mcp`), `/new`, `/openui <request>`, `/copy`, `/share` (clipboard transcript), and explicit TUI-only notices (`/update`, `/fullscreen`, `/quit`, plus not-yet-wired ones like `/import`, `/btw`, `/heartbeat`).
- *Bridge-side actions* POST to `/api/chat/command` (`web/server/src/handlers/chat-command.ts`), which calls bridge methods: `session`, `name`, `context`, `system-prompt`, `export`, `reload`, `tree` (with optional branch navigation), `fork`, and `clone` (fork/clone return `{ newSessionId, selectedText }`, and the client resumes into the new session). Every result — success or failure — is echoed into the transcript.
- *Engine-side session commands* — exactly `/compact`, `/refine`, `/goal`, `/autonomous` — return `null` from `resolveLocalSlashAction`, so the composer sends the original slash text as a normal message through `POST /api/chat`.

**Echo messages.** Echoes are created by `appendLocalMessage` (`web/app/src/lib/pi/use-pi-chat.ts`): assistant-role messages with `source: "local"`. They are never persisted to the transcript or sent to the engine — they mirror what the TUI's `showStatus`/`showError` prints. `groupMessages` in `fleet-pi-agent-chat.tsx` starts a new conversation turn whenever it sees a `source: "local"` assistant message, so echoes render standalone instead of being glued to the previous turn. Transcript helpers (`/share`, `/copy`) also skip `source: "local"` messages.

**Session commands end to end.** `parseBackendSessionCommand` (`web/server/src/session-commands.ts`) recognizes the four names on a single-line message; `handleChatPost` computes the result text up front (`initialRefinementCount` snapshot), subscribes to frames but suppresses them for command requests (the session-wide stream stays owned by the SSE channel), and after `bridge.prompt` — which awaits `promptAndWait` plus `waitForIdle` so a command queued behind a running turn completes first — writes one synthetic `done` frame with `requestKind: "session-command"`, a `source: "local"` assistant message built by `sessionCommandResultText` (`/refine` reports applied edits or the refinement error; `/goal` reports status and objective; others say `/name completed.`), and the current presentation. On the client, the command POST resolves its stream admission on the `start`/`queue` frames, and its `done` settles the optimistic user message without feeding the main turn reducer — the active turn's assistant bubble is left untouched.

```mermaid
graph TD
    SL["/ in composer"] --> OVL["InputSuggestionsOverlay<br/>filter buildSlashCommands list"]
    OVL --> SUB["submit /cmd args"]
    SUB --> RES["resolveLocalSlashAction"]
    RES -->|"UI-side"| UI["pickers · settings · clipboard · toasts"]
    RES -->|"bridge-side"| CMD["POST /api/chat/command<br/>session · name · context · system-prompt · export · reload · tree · fork · clone"]
    RES -->|"null (engine-side)"| CHAT["POST /api/chat<br/>/compact /refine /goal /autonomous"]
    UI --> ECHO["appendLocalMessage<br/>source: local echo"]
    CMD --> ECHO
    CHAT --> BR["bridge.prompt → promptAndWait + waitForIdle"]
    BR --> DONE["synthetic done<br/>requestKind: session-command"]
    DONE --> SETTLE["settle optimistic message,<br/>skip main reducer"]
```

## Key modules

| Module | What it does |
| --- | --- |
| `web/app/src/lib/pi/slash-commands.ts` | `WEB_BUILTIN_SLASH_COMMANDS` table, alias map, `parseSlashInput`, `resolveLocalSlashAction` dispatch, `buildSlashCommands` palette merge. |
| `web/app/src/lib/pi/use-local-slash-actions.ts` | `applyLocalSlashAction` — UI actions, `/api/chat/command` calls, echo formatting, fork picker wiring. |
| `web/app/src/lib/pi/use-chat-workspace-data.ts` | Composes the palette list (`buildSlashCommands` with resources + command catalog) and routes submit/select into the slash hooks. |
| `web/app/src/lib/pi/use-pi-chat.ts` | `appendLocalMessage` — the `source: "local"` echo factory. |
| `web/design/src/components/registry/beui/agents/input-bar.tsx` | Slash suggestion overlay: query matching, keyboard handling, insert-vs-consume selection. |
| `web/design/src/components/product/fleet-pi/chat-command-palette.tsx` | The separate Cmd+K command palette (sessions, panels, theme). |
| `web/design/src/components/product/fleet-pi/chat/fleet-pi-agent-chat.tsx` | `groupMessages` turn boundary for `source: "local"` messages. |
| `web/server/src/handlers/chat-command.ts` | `POST /api/chat/command` — bridge-backed commands (`session`, `name`, `context`, `system-prompt`, `export`, `reload`, `tree`, `fork`, `clone`). |
| `web/server/src/handlers/chat-commands.ts` | `GET /api/chat/commands` — server catalog merged into the palette (builtins, skills, prompts, extension commands). |
| `web/server/src/session-commands.ts` | `parseBackendSessionCommand` (`compact`/`refine`/`goal`/`autonomous`) and `sessionCommandResultText` for the echo. |
| `web/server/src/handlers/chat.ts` | Session-command flow inside `handleChatPost`: suppressed frame subscription, `requestKind: "session-command"` completion. |

## Configuration and extension points

- `enableSkillCommands` (chat settings, surfaced through `GET /api/chat/settings`) turns `/skill:<name>` entries on; prompts and extension commands always appear when present.
- Adding a built-in: append to `WEB_BUILTIN_SLASH_COMMANDS`, and either return a new `LocalSlashAction` variant (handle it in `applyLocalSlashAction`'s exhaustive switch) or let it fall through to the engine by returning `null`.
- Adding a bridge command: extend the `switch` in `web/server/src/handlers/chat-command.ts` with a bridge call; the client side goes through the existing `chatCommand(command, args)` helper and an echo line.
- Adding an engine session command: add the name to `BACKEND_SESSION_COMMAND_NAMES` in `web/server/src/session-commands.ts` and give it a result text branch in `sessionCommandResultText`; the engine must also accept the command itself (upstream runtime — see the [runtime pin](overview--glossary)).
- Aliases mirror the TUI's server-side resolution; update `SLASH_COMMAND_ALIASES` alongside `resolveLocalSlashAction` when the upstream list changes.

## Integration with the rest of the system

Echo messages rely on the chat message model and rendering described in [chat state](packages--web-app--chat-state) and [streaming chat](features--streaming-chat). `/refine` and `/goal` write into [session presentation](features--session-presentation) (refinement records, goal state), which the insights panel and activity list display. `/fork` and `/clone` reuse the fork picker and session resume flow from [projects and sessions](features--projects-and-sessions). `/openui` kicks off the OpenUI artifact pipeline described in [OpenUI artifacts](features--openui-artifacts). Command HTTP endpoints are part of [web API](api--web-api).
