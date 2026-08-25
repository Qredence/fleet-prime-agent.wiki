# Fleet Prime Agent overview

Fleet Prime Agent is Qredence's persistent local workspace for coding and research with AI. It pairs a multi-project web chat (the Fleet product, under `web/`) with the upstream Prime Agent engine (vendored under `packages/` and `prime-agent-runtime/`), so one agent runtime can work through IPython, shell commands, file edits, plans, and subagents while sessions survive browser closes.

## Who uses it

- **Developers and researchers** who want an agent working inside a real project directory, with a chat interface that renders every tool call as a card: IPython cells, bash output, diffs, plans, subagent activity.
- **TUI users** who prefer the terminal: `prime-agent` launches the same engine in interactive mode.
- **Engine contributors** who work on Prime Agent itself. The engine lives verbatim in this repo for integration testing; changes go to `PrimeIntellect-ai/prime-agent` upstream and arrive via sync.

## The two halves

| Half | Location | Package manager | Ownership |
| --- | --- | --- | --- |
| Engine | `packages/{ai,agent,tui,coding-agent}`, `prime-agent-runtime/` | root npm workspace | Vendored from `PrimeIntellect-ai/prime-agent`, pinned by the `UPSTREAM` manifest. Never edited locally. |
| Fleet product | `web/app`, `web/design`, `web/server`, `web/protocol` | pnpm 11 workspace under `web/` | Qredence-owned. The only place product code lives. |

The boundary is deliberate: browser code talks HTTP only (NDJSON + SSE), `web/server/src/prime-bridge.ts` is the sole importer of `@earendil-works/*` engine packages, and `node scripts/sync-upstream.mjs --verify` fails CI if vendored dirs drift.

## What the agent can do

- Persistent IPython kernel for file operations, data analysis, and command execution
- Shell commands, file edits, code preview
- Plan writing and execution with approval gates
- Recursive subagents (RLM) with configurable depth limits
- Skills (executable markdown), slash commands, MCP tools
- Web search, provider management across ~20 LLM providers

## Quick links

- Architecture: [Architecture](overview--architecture)
- Install and run: [Getting started](overview--getting-started)
- Terms: [Glossary](overview--glossary)
- Stats snapshot: [By the numbers](by-the-numbers)
- History: [Lore](lore)
- Working in this repo: [How to contribute](how-to-contribute)

## Key source files

| File | Purpose |
| --- | --- |
| `README.md` | Product summary and install instructions |
| `AGENTS.md` | Development rules, git safety rules, upstream-sync policy |
| `UPSTREAM` | Pins the vendored engine version (currently v0.8.0) |
| `fleet-prime.sh` | User-facing launcher (`fleet-prime install`, dev server) |
| `package.json` | Root npm workspace scripts (`check`, build, release) |
