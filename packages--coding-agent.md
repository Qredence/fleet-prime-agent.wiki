# coding-agent

> **Vendored package.** `packages/coding-agent/` is a verbatim copy of upstream
> `PrimeIntellect-ai/prime-agent` v0.8.0, pinned by the root `UPSTREAM` manifest.
> **Never edit it in this repo.** Change fleet behavior in `web/server` or
> contribute upstream, then sync with `node scripts/sync-upstream.mjs --apply <tag>`.
> `npm run check` fails on any drift (`check:upstream`).

Active contributors: Mario Zechner, kt, Armin Ronacher

## Purpose

`@earendil-works/pi-coding-agent` is the engine package: it owns the `AgentSession`
runtime, the IPython-backed default toolset, session persistence, skills,
extensions, MCP integration, settings/model resolution, and every run mode
(interactive TUI, headless daemon, RPC, ACP, print). Everything else in the
product either consumes this package (`web/server`) or supports it
(`packages/ai`, `packages/agent`, `packages/tui`).

## Directory layout

```
packages/coding-agent/
├── package.json            # bin "pi", exports "." and "./hooks"
├── skills/                 # bundled skills (edit, websearch, refine, linear, ...)
├── examples/               # sdk/ and extensions/ sample programs
├── test/                   # vitest suites; test/suite/harness.ts faux-provider harness
└── src/
    ├── cli.ts              # thin launcher: Node version guard, then dynamic import
    ├── cli-main.ts         # runCli(): arg dispatch into main()
    ├── cli/                # args parsing, daemon launch/list/ps commands, session resolver
    ├── bun/                # Bun binary entry (register-bedrock, sandbox env restore)
    ├── config.ts           # agent dir (~/.prime/agent), paths, VERSION
    ├── migrations.ts       # config/session layout migrations
    ├── main.ts             # CLI orchestration: args -> createAgentSession -> mode
    └── core/               # engine core (see below)
        ├── agent-session.ts        # AgentSession: prompt loop, events, compaction hooks
        ├── agent-session-services.ts / -runtime.ts / -config.ts   # services/config/runtime split
        ├── sdk.ts                  # createAgentSession programmatic surface
        ├── session-manager.ts      # JSONL transcripts (version 3 schema)
        ├── session-file-actions.ts / session-lease.ts / session-resolver.ts
        ├── tools/                  # bash, edit, ipython, truncation, previews
        ├── kernel/                 # managed IPython kernel (boot-gate, bootstrap, fork-server)
        ├── skills.ts / skill-blocks.ts
        ├── extensions/             # loader.ts, runner.ts, types.ts, builtin/
        ├── mcp/                    # McpManager, MCP command, ACP MCP types
        ├── prompts/                # rlm.ts system-prompt fragments; system-prompt.ts builder
        ├── compaction/             # context compaction and branch summaries
        ├── settings-manager.ts     # settings.json layers (global/project)
        ├── model-registry.ts / model-resolver.ts / prime-inference-*.ts
        ├── rlm-runtime.ts / rlm-max-depth.ts / autonomous.ts
        ├── refinement/             # /refine self-improvement loop
        ├── slash-commands.ts / keybindings.ts / event-bus.ts / messages.ts
        └── export-html/            # session HTML export templates
    └── modes/
        ├── daemon/         # ~26 modules: supervisor, workers, protocol, catalogs
        ├── interactive/    # TUI mode + components/ + theme/
        ├── rpc/            # JSONL RPC mode for embedding clients
        ├── acp/            # Agent Client Protocol adapter
        ├── agent-connection/ # DaemonAgentConnection / InProcessAgentConnection seam
        ├── agents-view/    # multi-session roster view
        └── session-worker/ # private framing for owned worker processes
```

## Key abstractions

| Abstraction | File | Role |
|---|---|---|
| `AgentSession` | `packages/coding-agent/src/core/agent-session.ts` | One agent conversation: prompt loop, abort, model cycling, compaction, extension event fan-out |
| `createAgentSession` | `packages/coding-agent/src/core/sdk.ts` | Programmatic factory wiring auth, models, resources, tools, MCP |
| `AgentSessionServices` | `packages/coding-agent/src/core/agent-session-services.ts` | Shared service bundle (auth, settings, registry, resource loader, MCP) created once, reused across sessions |
| `SessionManager` | `packages/coding-agent/src/core/session-manager.ts` | Append-only JSONL transcript with branching, labels, migration |
| `KernelManager` | `packages/coding-agent/src/core/kernel/index.ts` | Managed IPython kernel over ZeroMQ/Jupyter protocol 5.3 |
| `ExtensionRunner` | `packages/coding-agent/src/core/extensions/runner.ts` | Loads and runs TypeScript extensions, dispatches lifecycle events |
| `McpManager` | `packages/coding-agent/src/core/mcp/mcp-manager.ts` | Registers MCP providers/servers and gates built-in MCP skills by auth |
| `ModelRegistry` | `packages/coding-agent/src/core/model-registry.ts` | Built-in + custom models, API-key/OAuth resolution, custom providers |
| `SettingsManager` | `packages/coding-agent/src/core/settings-manager.ts` | Layered settings (compaction, retry, images, terminal, MCP servers) |
| `AgentConnection` | `packages/coding-agent/src/modes/agent-connection/index.ts` | Uniform seam over daemon RPC or in-process session for UIs |

## How it works

1. `packages/coding-agent/src/cli.ts` guards the Node version, then dynamically imports
   `packages/coding-agent/src/cli-main.ts`, whose `runCli()` parses argv via
   `packages/coding-agent/src/cli/args.ts` and delegates to `packages/coding-agent/src/main.ts`.
2. `main()` builds `AgentSessionServices` once (`createAgentSessionServices`) and then a
   runtime (`createAgentSessionRuntime`) plus the concrete session
   (`createAgentSessionFromServices`). The SDK path can skip services and call
   `createAgentSession` directly with defaults.
3. `AgentSession.prompt()` converts user input plus resource-loaded context (skills,
   project files, prompt templates) through `packages/coding-agent/src/core/system-prompt.ts`,
   drives the `Agent` loop from `@earendil-works/pi-agent-core`, and streams model calls
   via `@earendil-works/pi-ai`.
4. Each session emits `AgentSessionEvent`s consumed by the active mode: interactive TUI
   rendering, daemon event envelopes, or RPC frames.
5. Tools execute through `packages/coding-agent/src/core/tools/`: `ipython` (default),
   `bash`, and `edit`. The IPython tool boots the managed kernel
   (`packages/coding-agent/src/core/kernel/`) which loads the `prime-agent-runtime`
   Python shim for RLM recursion.
6. Long sessions compact via `packages/coding-agent/src/core/compaction/`, producing
   compaction or branch-summary entries appended by `SessionManager`.

```mermaid
graph TD
    CLI["cli.ts -> cli-main.ts -> main.ts"] --> Svc["createAgentSessionServices"]
    Svc --> Runtime["createAgentSessionRuntime"]
    Runtime --> AS["AgentSession"]
    AS --> Agent["Agent (pi-agent-core)"]
    Agent --> Provider["pi-ai provider stream"]
    AS --> Tools["tools/ ipython bash edit"]
    Tools --> Kernel["KernelManager ZMQ"]
    Kernel --> PyKernel["ipykernel + prime-agent-runtime shim"]
    AS --> Events["AgentSessionEvent stream"]
    Events --> Modes["modes/ interactive daemon rpc acp"]
    Modes --> Conn["AgentConnection seam"]
```

## Integration points

- `web/server/src/prime-bridge.ts` imports `createAgentSessionFromServices`,
  `createAgentSessionServices`, `IpythonKernelProvisioner`, `AuthStorage`,
  `SessionManager` from `@earendil-works/pi-coding-agent` and drives sessions in-process;
  see [packages/web-server](packages--web-server) and [features/streaming-chat](features--streaming-chat).
- The daemon exposes the same sessions over a local socket for CLI attach; see
  [coding-agent daemon](packages--coding-agent--daemon) and [api/daemon-protocol](api--daemon-protocol).
- Sibling engine packages: [`packages/agent`](packages--agent) (loop),
  [`packages/ai`](packages--ai) (providers), [`packages/tui`](packages--tui) (terminal widgets).
- Layer map: [overview/architecture](overview--architecture).

## Entry points for modification

None locally — the package is vendored. Upstream modification seams, in rough order
of frequency: `packages/coding-agent/src/core/extensions/` (new extension APIs),
`packages/coding-agent/src/core/tools/` (tool contracts),
`packages/coding-agent/src/core/agent-session.ts` (session semantics),
`packages/coding-agent/src/core/kernel/` (kernel lifecycle). After any upstream
release that changes `createAgentSession`, `AgentSessionEvent`, `ExtensionUIContext`,
or `IpythonKernelProvisioner`, update `web/server` in the same sync PR per
`AGENTS.md`.

## Key source files

| File | Contents |
|---|---|
| `packages/coding-agent/src/cli.ts` | Node-version guard entry |
| `packages/coding-agent/src/cli-main.ts` | `runCli()` dispatch |
| `packages/coding-agent/src/main.ts` | CLI orchestration into modes |
| `packages/coding-agent/src/config.ts` | Agent dir `~/.prime/agent`, logs, session dirs, `VERSION` |
| `packages/coding-agent/src/index.ts` | Public SDK exports |
| `packages/coding-agent/src/core/agent-session.ts` | Core session class (~11.7k lines) |
| `packages/coding-agent/src/core/sdk.ts` | `createAgentSession` factory |
| `packages/coding-agent/src/core/session-manager.ts` | JSONL transcript store |
| `packages/coding-agent/src/core/settings-manager.ts` | Settings layers |
| `packages/coding-agent/src/core/model-registry.ts` | Model/provider catalog and auth |
| `packages/coding-agent/src/core/skills.ts` | Skill discovery and formatting |
| `packages/coding-agent/src/test/suite/harness.ts` | Faux-provider test harness |

Sub-pages: [tools](packages--coding-agent--tools), [kernel](packages--coding-agent--kernel),
[skills and extensions](packages--coding-agent--skills-and-extensions), [rlm-runtime](packages--coding-agent--rlm-runtime),
[daemon](packages--coding-agent--daemon), [interactive mode](packages--coding-agent--interactive-mode), [SDK](packages--coding-agent--sdk).
