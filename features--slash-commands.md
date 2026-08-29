# Slash commands

Active contributors: Zachary BENSALEM

The composer understands two classes of slash input. Backend session commands (`/compact`, `/refine`, `/goal`, `/autonomous`) are sent through the normal chat transport and executed by the upstream engine's `AgentSession` command executor; the web UI never interprets them. Everything else is a client-side command: dispatched in the browser, either purely local (open the model picker, copy the last reply) or backed by a small bridge endpoint (`POST /api/chat/command`). Autocomplete for both classes comes from `GET /api/chat/commands` merged with the client's builtin catalog.

## Purpose

Slash commands give the web port parity with the Prime Agent TUI's command surface without routing UI-only concerns through the engine. Local commands resolve instantly and echo their result into the transcript as a non-persisted local message; engine commands run as real turns with a synthetic completion message describing the outcome.

## How it works

```mermaid
flowchart TD
    A[Composer input /cmd args] --> B{handleLocalSlashSubmit}
    B -->|resolveLocalSlashAction returns action| C[Local dispatch in browser]
    C --> C1[UI rewrite: model/effort/settings/new/openui]
    C --> C2[POST /api/chat/command: session/name/context/export/fork/clone/tree/reload]
    C --> C3[Local echo: logs/share/copy/hotkeys/changelog]
    B -->|returns null: compact/refine/goal/autonomous/prompts/skills| D[sendMessage via POST /api/chat]
    D --> E[parseBackendSessionCommand on server]
    E -->|match| F[Engine AgentSession executes command]
    F --> G[Synthetic done frame with sessionCommandResultText]
    E -->|no match| H[Sent to the model as ordinary prompt text]
```

### Backend session commands

`web/server/src/session-commands.ts` defines the server-side recognition:

- `BACKEND_SESSION_COMMAND_NAMES` is exactly `compact`, `refine`, `goal`, `autonomous`.
- `parseBackendSessionCommand(text)` matches `^\/(\S+)(?:\s+([\s\S]*))?$` on single-line input only (any line break disqualifies), trims the args, and returns the parsed command.
- `sessionCommandResultText(command, presentation, initialRefinementCount)` renders the terminal message for the web transcript: `/refine` reports `Refined continual harness state: N edits applied.` from the newest presentation refinement (or the refinement error), `/goal` reports `Goal <status>: <objective>` or `No active goal.`, and the rest report `/<name> completed.`

In `handleChatPost` (`web/server/src/handlers/chat.ts`), when the assembled prompt (message plus attachment context) parses as a backend command:

1. The handler records `initialRefinementCount` from the current presentation before prompting.
2. The POST response's event listener skips all live session frames (`if (backendSessionCommand) return`) — session commands share the session-wide event stream with any active turn, and the SSE channel owns the live frames.
3. The `start` frame is tagged `requestKind: "session-command"`.
4. `PrimeBridge.prompt` forwards the text to `connection.promptAndWait` and, because the command may queue behind an active turn, additionally awaits `connection.waitForIdle()` before resolving.
5. After resolution the handler writes a single synthetic `done` frame whose message text is `sessionCommandResultText(...)`, then closes the stream.

The client treats `requestKind: "session-command"` frames specially in `use-pi-chat-messaging.ts`: the `start` frame resolves the queued submission's admission, and the `done` frame settles the optimistic user message and appends the result message locally instead of running it through the turn reducer, so it cannot clobber the assistant bubble of the main stream.

### Client-side slash commands

`web/app/src/lib/pi/slash-commands.ts` is the dispatcher (a web port of the TUI's builtin command chain). On submit, `parseSlashInput` extracts `/cmd args`; aliases are resolved first, mirroring the TUI mapping:

| Alias | Resolves to |
| --- | --- |
| `/clear` | `/new` |
| `/usage` | `/context` |
| `/thinking` | `/effort` |
| `/rename` | `/name` |
| `/side` | `/btw` |

`resolveLocalSlashAction(command, args)` returns a `LocalSlashAction` for every locally handled command and `null` for `compact`, `refine`, `goal`, `autonomous` (and anything unknown), which fall through to the normal chat transport. `useLocalSlashActions` (`web/app/src/lib/pi/use-local-slash-actions.ts`) executes the actions:

- **UI rewrites, no backend call:** `/model [provider/id]` sets a known model directly or opens the model picker; `/effort [level]` sets the thinking level when valid for the current model or opens the effort picker; `/settings` and `/config` open Settings tabs (appearance, chat); `/login` opens the providers tab; `/new` starts a session; `/openui <request>` triggers an OpenUI artifact request (see [OpenUI artifacts](features--openui-artifacts)).
- **Bridge commands via `POST /api/chat/command`** (`web/server/src/handlers/chat-command.ts`): `/session` (info echo), `/name <name>` (rename), `/context` (token/context usage), `/system-prompt` (full system prompt echo), `/export [path]` (HTML or JSONL export), `/reload` (keybindings, extensions, skills, prompts, themes), `/tree [args]` (branch listing with `*` on the current leaf), `/fork [entry-id]` (fork into a new session, then resume it; without args the client fetches the tree and opens a fork picker dialog), `/clone` (duplicate at the current leaf, then resume).
- **Purely local echoes:** `/share` copies the transcript as markdown to the clipboard (Gist upload is TUI-only), `/copy` copies the last assistant message, `/logs` points at `~/.prime/agent/log/`, `/hotkeys` lists the web key bindings, `/changelog` links the repository changelog, `/agents` lists saved sessions from the client's session list.
- **TUI-only, explicitly not wired:** `/logout`, `/mcp [args]`, `/fast`, `/traces`, `/import`, `/btw`, `/update`, `/fullscreen`, `/quit`, `/rlm-max-depth`, `/heartbeat`, `/heartbeats`. Each produces an explanatory local message rather than silently sending the slash text to the model.

Results are echoed with `appendLocalMessage`, which adds an assistant-role message with `source: "local"` to the visible transcript. These echoes are never persisted and never sent to the engine; they stand in for the TUI's status/error toasts.

### Autocomplete catalog

`GET /api/chat/commands` (`web/server/src/handlers/chat-commands.ts`) assembles the catalog server-side:

- A builtin table of ~37 commands (the TUI surface, including TUI-only entries) with `source: "builtin"`.
- Skill commands as `skill:<name>` with `source: "skill"` and `passThrough: true`, only when the `enableSkillCommands` setting is on.
- Prompt commands from the resource loader with `source: "prompt"` and `passThrough: true`.
- Extension commands from each loaded extension's `commands` map with `source: "extension"`.
- Resource loading is cwd-scoped: `cwdForRequest` maps an optional `projectId` to a canonical path via the project registry, and `PrimeConfig.resourceLoaderFor(cwd)` builds a fresh `DefaultResourceLoader` per call. Loader diagnostics (skills, prompts, extensions) are returned alongside the command list.

The client merges this catalog with its dispatcher in `buildSlashCommands` (`slash-commands.ts`): client builtins always win over API entries with the same name (the server catalog is a short session-command subset in practice), unknown API commands appear as `extension`-category suggestions, and active skill/prompt resources from `GET /api/chat/resources` are added when skill commands are enabled. `useChatCommands` (React Query in `chat-queries.ts`) fetches per active project and feeds `use-chat-workspace-data.ts`, which passes `slashCommands` down to the input bar.

Composer UX: while the input matches `^\/([^\s/]*)$`, the input bar filters the catalog and shows a suggestion menu with keyboard navigation (`web/design/src/components/agents/input-bar.tsx`; `useSlashMatches` in `web/design/src/components/elements/composer.tsx`). Selecting a suggestion calls `onSlashCommandSelect`: `/openui` seeds the composer with its argument hint, commands with an immediate local action dispatch and clear the input, and everything else inserts the command text (with trailing space) for editing. On Enter, `send()` in `web/design/src/components/fleet-pi/chat/fleet-pi-input-bar-state.tsx` gives `onLocalSlashSubmit` first refusal; if it returns `false` the text goes through the regular chat path.

## Key source files

| File | Role |
| --- | --- |
| `web/server/src/session-commands.ts` | `parseBackendSessionCommand`, `sessionCommandResultText`, the four backend command names. |
| `web/server/src/handlers/chat.ts` | Backend-command POST flow: frame suppression, `requestKind`, synthetic `done`. |
| `web/server/src/handlers/chat-commands.ts` | `GET /api/chat/commands` catalog: builtins, skills, prompts, extensions, diagnostics. |
| `web/server/src/handlers/chat-command.ts` | `POST /api/chat/command` bridge endpoints for local commands (session, name, context, system-prompt, export, reload, tree, fork, clone). |
| `web/server/src/prime-bridge.ts` | `prompt` with `waitForIdle` for queued backend commands. |
| `web/app/src/lib/pi/slash-commands.ts` | Client dispatcher: builtin catalog, aliases, `resolveLocalSlashAction`, `buildSlashCommands`. |
| `web/app/src/lib/pi/use-local-slash-actions.ts` | Action execution, `/api/chat/command` runner, transcript echoes, fork picker. |
| `web/app/src/lib/pi/use-pi-chat-messaging.ts` | `requestKind: "session-command"` frame handling during turns and queued submissions. |
| `web/design/src/components/agents/input-bar.tsx` | Slash suggestion menu rendering and keyboard handling. |
| `web/design/src/components/fleet-pi/chat/fleet-pi-input-bar-state.tsx` | Submit interception (`onLocalSlashSubmit`) and suggestion selection wiring. |

## Edge cases and known gaps

- `/refine` and `/goal` mutate the session presentation; their visible effects (refinement edit lists, goal status) are documented in [Session presentation](features--session-presentation).
- A backend command sent while a turn is active queues behind it; the POST stays open until `waitForIdle()` resolves, and the `queue` frame from the main stream reports the pending item.
- Multi-line input never matches `parseBackendSessionCommand`, so a `/compact` prompt with a newline is sent to the model as plain text.
- `/import`, `/btw`, `/fast`, `/traces`, `/mcp`, `/heartbeat(s)`, and `/rlm-max-depth` are deliberate stand-ins: they echo guidance instead of executing, to keep the slash text from falling through to the LLM.
- Server catalog entries cannot override client builtins by design; if the engine gains a command whose name collides with a client builtin, the client wins until the dispatcher is updated.

## Related pages

- [Streaming chat](features--streaming-chat) — the POST/SSE transports these commands ride on.
- [Session presentation](features--session-presentation) — what `/refine` and `/goal` mutate.
- [OpenUI artifacts](features--openui-artifacts) — the `/openui` request flow.
- [Web API](api--web-api) — `/api/chat/commands` and `/api/chat/command` endpoint details.
- [Web design](packages--web-design) — composer and suggestion menu components.
