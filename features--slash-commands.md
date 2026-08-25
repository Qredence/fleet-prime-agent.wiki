# Slash commands

Active contributors: kt, Mario Zechner, Zachary BENSALEM

Slash commands are one surface with three execution sites: pure client
actions (open pickers, echo info), bridge calls (`POST /api/chat/command`),
and backend session commands that the engine executes inside the normal chat
transport. The engine's canonical list and aliases live in
`packages/coding-agent/src/core/slash-commands.ts` (vendored; see
[coding-agent index](packages--coding-agent)); the web port
mirrors them rather than importing terminal code.

## Engine slash commands vs fleet local actions

The composer parses `/cmd args` locally
(`web/app/src/lib/pi/slash-commands.ts`, `parseSlashInput`) and first tries
`resolveLocalSlashAction`. Local resolution covers:

- **UI rewrites**: `/model [key]` opens the model picker,
  `/effort [level]` opens or applies a thinking level, `/settings`,
  `/new`, `/login` (Providers tab), `/logout`, `/mcp` (Settings).
- **Bridge actions** via `web/app/src/lib/pi/use-local-slash-actions.ts`
  posting to `POST /api/chat/command`
  (`web/server/src/handlers/chat-command.ts`): `session`, `name`,
  `context`, `system-prompt`, `export` (HTML default, `.jsonl` by
  extension), `reload`, `tree [entryId]`, `fork <entryId>`,
  `clone`. Results are echoed into the transcript as local assistant
  messages (`appendLocalMessage`) — visible to the user, never sent to the
  model.
- **TUI-only stubs**: `/update`, `/fullscreen`, `/quit`, `/copy`,
  `/changelog`, `/hotkeys`, `/traces`, `/heartbeats` respond with explicit
  "not available in the web port" notes.

Aliases resolve before dispatch, mirroring the engine's
`resolveBuiltinSlashCommandName`: `clear` -> `new`, `usage` -> `context`,
`thinking` -> `effort`, `rename` -> `name`, `side` -> `btw`.

Anything not claimed locally — including the four session commands — falls
through to the normal send path. Backend session commands
(`web/server/src/session-commands.ts`, names shared with the engine's
`SESSION_SLASH_COMMAND_NAMES`) are `/compact [instructions]`, `/refine`,
`/goal [objective]`, and `/autonomous`: `handleChatPost` detects them,
suppresses live turn frames on the POST response, lets the engine run the
command through `AgentSession.prompt(..., queueIfBusy)`, waits for
`waitForSessionInputIdle()`, then emits a synthetic `done` whose text is
derived from the presentation snapshot (`sessionCommandResultText`). On the
client these completions settle the optimistic user message without feeding
the reducer's active turn.

## Autocomplete endpoint

`GET /api/chat/commands?projectId=` (`web/server/src/handlers/
chat-commands.ts`) returns the catalog used for suggestions:

- builtins with descriptions and argument hints;
- skill commands as `skill:<name>` (when `enableSkillCommands` is set);
- prompt-template commands from the resource loader;
- extension commands registered by loaded extensions;
- loader diagnostics alongside.

The client merges this with its own dispatcher list via `buildSlashCommands`
(`web/app/src/lib/pi/slash-commands.ts`) — API results never replace local
builtins — and layers active skills/prompts from `GET /api/chat/resources`
as extra entries categorized `builtin | extension | prompt | skill`.
Suggestions render in the composer's slash menu (typing `/` opens it).

## /refine workflow pointer

`/refine` is a backend session command: it asks the engine to refine
continual-harness state — prompt notes, skills, subagents, memory — and the
result lands as a refinement record in the session presentation
(`PrimeAgentRefinement` with per-edit applied/error status), emitted as a
revision-gated `presentation` frame and persisted to
`session-artifacts/<sessionId>/presentation.json`. The synthetic done text
reports how many edits applied; failures surface as error-status records.
See [streaming chat](features--streaming-chat) for the frame flow and
[sessions](features--sessions-and-branching) for sidecar durability.

## /login

`/login` resolves locally to `{type: "open-providers"}` — it opens Settings
on the Providers tab, where API keys are entered and OAuth logins run
([providers](features--providers-and-models),
[OAuth](features--oauth)). `/logout` explains that provider sign-out is handled
through Fleet Prime CLI commands. MCP server logins (`/mcp login <name>`)
are described in [mcp](features--mcp).

Related pages: [tool-cards](features--tool-cards) for the question-card machinery
that some extension commands trigger, [web-app](packages--web-app) for
the client hook wiring.
