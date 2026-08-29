# Fleet Prime Agent

Fleet Prime Agent is Qredence's persistent local workspace for coding and research with AI. It pairs a multi-project web chat interface with the upstream [Prime Agent](https://github.com/PrimeIntellect-ai/prime-agent) engine, so an agent can work through IPython, shell commands, file edits, plans, and subagents while sessions stay available after the browser closes.

## What this repository contains

The repository holds the Fleet product and its distribution, not the agent engine:

- **`web/`** — the standalone web product. An isolated pnpm workspace with four packages: `app` (TanStack Start frontend + API route shells), `server` (the only layer that imports `prime-agent`), `design` (component library), and `protocol` (typed wire contracts).
- **`packages/fleet-prime/`** — the thin launcher package. Its `fleet-agent` binary resolves the pinned stock runtime from `node_modules` and serves the built web bundle.
- **`PRIME_AGENT_RUNTIME.json`** — the runtime pin: upstream tarball URL and SHA-256 for `prime-agent` 0.8.1. The engine is installed, never vendored or patched.
- **`scripts/`, `install.sh`, `fleet-prime.sh`** — release packaging, runtime-manifest checks, and the source installer.
- **`.github/`, `.circleci/`** — CI: build/check/test on push and PR, nightly sanity, release packing, changelog fragment gate.

The browser never imports the runtime. It speaks HTTP only (NDJSON turn streams + SSE event replay), and `web/server` adapts the Prime Agent daemon to that contract. See [Architecture](overview--architecture) for the full picture.

## How to use it

```bash
git clone https://github.com/Qredence/fleet-prime-agent.git
cd fleet-prime-agent
./fleet-prime.sh install     # installs deps, builds the release, links fleet-agent
cd /path/to/your/project
fleet-agent                  # open the printed local URL
```

On first use, add a provider in **Settings → Providers** (or run `/login`) and pick a model in the composer. The upstream terminal interface remains available via `prime-agent`; Fleet installs as `fleet-agent` and never shadows it. Details in [Getting started](overview--getting-started).

## What it does

- Keeps project sessions, attachments, and workspace navigation in a local web interface bound to `127.0.0.1`.
- Streams agent work as dedicated cards for IPython, shell commands, edits, plans, subagents, and interactive questions.
- Gives the agent a persistent managed IPython kernel for file operations, command execution, and tool use.
- Renders model-generated UI (OpenUI artifacts) in a strict CSP sandbox, plus session insights, RLM subagent trees, goals, and refinements.
- Supports recursive subagents, executable skills, and the `/refine` self-improvement workflow through backend session commands.

## Orientation

| If you want to… | Read |
| --- | --- |
| Understand the system shape | [Architecture](overview--architecture) |
| Run it locally or install it | [Getting started](overview--getting-started) |
| Learn the vocabulary | [Glossary](overview--glossary) |
| Start contributing | [How to contribute](how-to-contribute) |
| Browse the HTTP surface | [Web API](api--web-api) |
| Understand the runtime pin | [Runtime pin](packages--fleet-prime) and [Design decisions](background--design-decisions) |

## Security posture in one paragraph

Fleet Prime executes model-generated Python and project commands with your user permissions. It is a single-user local tool: the production launcher binds loopback only, validates `Host` and `Origin` headers, and has no auth layer. Worker and kernel processes improve lifecycle isolation and recovery; they are not a security sandbox. Use trusted repositories, instructions, skills, and extensions, and review changes before accepting them. See [Security](security) and `SECURITY.md` in the repo root.
