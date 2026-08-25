# Packages

Active contributors: Mario Zechner, kt, Armin Ronacher

Fleet Prime Agent contains two dependency trees. The engine packages under `packages/` are a verbatim copy of upstream [PrimeIntellect-ai/prime-agent](https://github.com/PrimeIntellect-ai/prime-agent) pinned by the root `UPSTREAM` manifest (currently v0.8.0) and are never edited locally. The Qredence product lives under `web/`: a multi-project chat interface whose only door into the engine is `web/server`.

## The two install worlds

- **Root: npm workspaces.** The root `package.json` declares `workspaces: ["packages/*", ...]`. `npm install` at the repo root builds the `@earendil-works/*` engine packages and wires them together with workspace links.
- **`web/`: pnpm workspace.** `web/package.json` (`@prime-agent/web-workspace`) manages `app`, `design`, `protocol`, and `server` with pnpm 11. Its `pnpm-workspace.yaml` pins overrides such as `"@earendil-works/pi-ai": "link:../packages/ai"` so every nested web dependency resolves engine code from the in-tree npm layout instead of the registry.

Never run plain `pnpm install` at the repo root or `npm install` inside `web/` — either one rewrites the wrong lockfile layout. See `AGENTS.md` for the recovery steps.

## Package map

| Package | Path | Role | Page |
| --- | --- | --- | --- |
| `@earendil-works/pi-ai` | `packages/ai` | Unified LLM streaming API, provider adapters, generated model catalog | [AI overview](packages--ai), [Providers](packages--ai--providers), [Models](packages--ai--models) |
| `@earendil-works/pi-agent-core` | `packages/agent` | Minimal agentic loop: tool cycle, streaming, steering queues | [Agent core](packages--agent) |
| `@earendil-works/pi-tui` | `packages/tui` | Terminal UI toolkit with differential rendering | [TUI](packages--tui) |
| `@earendil-works/pi-coding-agent` | `packages/coding-agent` | CLI, interactive TUI app, headless daemon, tools, sessions | [Coding agent](packages--coding-agent) |
| `prime-agent-runtime` | `prime-agent-runtime` | Python kernel-side shim (`src/rlm/`) for recursive subagents in the IPython kernel; installed into the kernel venv, not an npm package | [Architecture](overview--architecture) |
| `@prime-agent/web` | `web/app` | TanStack Start application: routes, chat hooks, `/api/*` wrappers | [Web app](packages--web-app) |
| `@prime-agent/web-design` | `web/design` | Qredence component library: chat shell, tool cards, OpenUI components | [Web design](packages--web-design) |
| `@prime-agent/web-protocol` | `web/protocol` | Wire contract between browser and server (`chat-protocol.ts`) | [Protocol](packages--web-protocol) |
| `@prime-agent/web-server` | `web/server` | Adapter that binds engine `AgentSession`s and maps events to protocol frames | [Web server](packages--web-server) |

## Dependency flow

```mermaid
graph LR
    AI["packages/ai"] --> AG["packages/agent"]
    TUI["packages/tui"]
    CA["packages/coding-agent"] --> AI
    CA --> AG
    CA --> TUI
    WS["web/server"] -->|"link: overrides"| CA
    WP["web/protocol"] <--> WS
    APP["web/app"] --> WP
    DES["web/design"] --> APP
```

Browser code imports only `@prime-agent/web-protocol` types; it never imports `@earendil-works/*` directly. All engine access funnels through `web/server/src/prime-bridge.ts`.

## Upstream sync

Because the four `packages/` directories and `prime-agent-runtime/` are vendored, changes arrive through `node scripts/sync-upstream.mjs --apply <tag>`, which replaces the vendored dirs, updates `UPSTREAM`, and regenerates `packages/ai/src/models.generated.ts`. `npm run check` verifies no local drift first. When a sync touches the surface the adapter consumes (`createAgentSession`, `AgentSessionEvent`, `SessionManager`, ...), `web/server` must be updated in the same PR.

## Related pages

- [Coding agent](packages--coding-agent) — consumer of all three engine libraries
- [Providers and models](features--providers-and-models) — user-facing provider management
- [Web server](packages--web-server) — the web adapter
- [Architecture](overview--architecture) — how the layers fit together
