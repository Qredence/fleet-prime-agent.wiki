# coding-agent skills and extensions

Active contributors: Mario Zechner, kt, Nico Bailon

## Purpose

The two resource systems that customize agent behavior without forking the engine:
**skills** (markdown/Python instruction packs loaded into context or the kernel) and
**extensions** (TypeScript modules hooking lifecycle events, registering tools,
commands, keybindings, and UI).

## Directory layout

```
packages/coding-agent/src/core/
├── skills.ts              # discovery + frontmatter parsing + prompt formatting
├── skill-blocks.ts        # parseSkillBlock(): <skill name="..."/> blocks in messages
├── resource-loader.ts     # DefaultResourceLoader: project files, skills, AGENTS.md
├── extensions/
│   ├── types.ts           # Extension, ExtensionContext/UIContext, ToolDefinition, events
│   ├── loader.ts          # discoverAndLoadExtensions() via jiti with package aliases
│   ├── runner.ts          # ExtensionRunner: event dispatch, commands, shortcuts, widgets
│   ├── wrapper.ts         # wrapRegisteredTool(s)
│   ├── bundled-modules.ts # virtual modules for Bun binary mode
│   ├── builtin/           # built-in extensions (e.g. herdr-agent-state)
│   └── index.ts
packages/coding-agent/skills/          # bundled skills shipped in the package
├── edit/  websearch/  compact/  refine/
├── rlm-heartbeat/  agent-message/  agent-observe/
└── linear/  notion/  prime-intellect/  skill-creator/
packages/coding-agent/examples/extensions/  # ~70 example extensions (permission gates, ssh, todo, ...)
```

## Key abstractions

| Abstraction | File | Role |
|---|---|---|
| `Skill` (`MarkdownSkill` / `PythonSkill`) | `packages/coding-agent/src/core/skills.ts` | Frontmatter-annotated unit (name <=64 chars, description <=1024); honors `.gitignore`-style ignore files |
| `loadSkillsFromDir` / `formatSkillsForPrompt` | `packages/coding-agent/src/core/skills.ts` | Discovery from global/project dirs; renders the skill catalog for the system prompt |
| `parseSkillBlock` | `packages/coding-agent/src/core/skill-blocks.ts` | Extracts `<skill>` invocation blocks from model output |
| `Extension` / `ExtensionFactory` | `packages/coding-agent/src/core/extensions/types.ts` | Module contract: event handlers, tools, commands, shortcuts, renderers |
| `ExtensionRunner` | `packages/coding-agent/src/core/extensions/runner.ts` | Loads factories, dispatches events (`BeforeAgentStart`, `ToolCall`, `SessionCompact`, ...), enforces reserved keybinding conflicts |
| `discoverAndLoadExtensions` | `packages/coding-agent/src/core/extensions/loader.ts` | jiti-based TS loading with aliases to workspace packages (`@earendil-works/*`, typebox) |
| `ToolDefinition` | `packages/coding-agent/src/core/extensions/types.ts` | typebox schema + execute + optional custom render |
| `ExtensionUIContext` | `packages/coding-agent/src/core/extensions/types.ts` | Mode-provided UI: select/confirm/input dialogs, notify, widgets, status, working indicator |

## How it works

1. `DefaultResourceLoader` (`packages/coding-agent/src/core/resource-loader.ts`) scans
   the agent dir and project cwd for skills and context files during session creation;
   results feed `packages/coding-agent/src/core/system-prompt.ts`.
2. Markdown skills contribute instructions on invocation; Python skills additionally
   declare an import name so the kernel pre-imports them as callable modules
   (see [coding-agent kernel](packages--coding-agent--kernel)).
3. The model invokes skills through `<skill name="...">...</skill>` blocks parsed by
   `packages/coding-agent/src/core/skill-blocks.ts`; `AgentSession` records a
   `SkillInvocationMessage` and dispatches lifecycle events.
4. Extensions are discovered from configured directories plus flags, compiled on load by
   jiti, and registered into `ExtensionRunner`. Runner dispatch order respects factory
   registration; errors are captured per-extension without killing the session.
5. Extension tools are wrapped (`wrapRegisteredTools`) and can replace built-in tool
   rendering or behavior via `ToolCallEvent` interception.
6. Each mode supplies an `ExtensionUIContext`: interactive mode renders real TUI dialogs;
   RPC and daemon modes serialize dialog requests to the connected client (this is the
   path `web/server` implements — see [packages/web-server](packages--web-server)).

```mermaid
graph TD
    RL["ResourceLoader reload"] --> Skills["skills discovered"]
    RL --> Ctx["project context files"]
    Skills --> SP["system-prompt builder"]
    SP --> AS["AgentSession"]
    AS -->|"model emits skill block"| SB["parseSkillBlock"]
    Loader["discoverAndLoadExtensions jiti"] --> Runner["ExtensionRunner"]
    Runner -->|"tools"| AS
    Runner -->|"events BeforeAgentStart ToolCall SessionCompact"| AS
    AS --> UI["ExtensionUIContext"]
    UI --> TUI["interactive TUI dialogs"]
    UI --> Wire["RPC/daemon dialog frames -> fleet PendingDialogRegistry"]
```

## Integration points

- Bundled skills under `packages/coding-agent/skills/` are copied into dist builds.
- Fleet maps extension dialogs over HTTP/SSE through
  `web/server/src/pending-dialogs.ts`; wire shapes live in
  `web/protocol/src/chat-protocol.ts` — see [features/streaming-chat](features--streaming-chat).
- Example programs: `packages/coding-agent/examples/extensions/README.md`.

## Entry points for modification

Vendored — upstream only. New extension capabilities belong upstream in
`packages/coding-agent/src/core/extensions/`; new bundled skills in
`packages/coding-agent/skills/`. Fleet-side, only the `ExtensionUIContext`
implementation inside `web/server/src/prime-bridge.ts` is ours.

## Key source files

| File | Contents |
|---|---|
| `packages/coding-agent/src/core/skills.ts` | Skill model and discovery (~620 lines) |
| `packages/coding-agent/src/core/extensions/loader.ts` | jiti loading + module aliases |
| `packages/coding-agent/src/core/extensions/runner.ts` | Lifecycle dispatch (~1.1k lines) |
| `packages/coding-agent/src/core/extensions/types.ts` | Full extension API surface (~1.4k lines) |
| `packages/coding-agent/src/core/resource-loader.ts` | Project/global resource aggregation |
