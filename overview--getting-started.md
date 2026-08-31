# Getting started

## Prerequisites

- Node.js >= 22.12.0 (repo-wide `engines` floor)
- pnpm (the workspace resolves through the root `pnpm-lock.yaml`; `pnpm install` at the root installs everything)
- Python 3.10+ on PATH if you will use managed IPython kernels
- A browser for the web app; a terminal for the engine CLI

The upstream engine itself is not a prerequisite you install manually: `PRIME_AGENT_RUNTIME.json` pins it (currently 0.8.1, served from Qredence's R2 mirror as checksum-verified tarballs), and `pnpm run check` verifies the pin via `check:runtime`.

## Clone and install

```bash
git clone https://github.com/Qredence/fleet-prime-agent.git
cd fleet-prime-agent
pnpm install
```

Never run `npm install` at the repo root: it drops a `package-lock.json` and rewrites `node_modules` to an npm layout. If that happens, delete `package-lock.json` and `node_modules` and re-run `pnpm install` (full recovery in `docs/guides/web-interface.md`).

## Validate your checkout

```bash
pnpm run check
```

This runs the runtime-manifest check, Biome lint/format, typechecks, source-installer checks, and rendering-contract tests. It does not run the test suites; run those per package when needed (see [testing](how-to-contribute--testing)). `check` must be clean before any commit that changes code.

## Daily commands

| Command | What it does |
| --- | --- |
| `pnpm install` | Install/refresh the whole workspace |
| `pnpm run check` | Full validation gate (no tests) |
| `pnpm --filter @prime-agent/web run test` | Web app vitest suite |
| `pnpm run test:web` | Web test target |
| `pnpm run build:web:release` | Production web build + bundle-contract check + package assembly |

Commands an agent in this repo must not run on its own: `pnpm run dev:web`, `pnpm run build` (except authorized release builds), `pnpm test`. Release builds are driven by CI or an explicit release task.

## Use the released product

```bash
npm install -g @qredence/fleet
fleet-agent
```

`fleet-agent` serves the web app locally (default host/port printed on boot) and connects it to the engine daemon. `fleet-agent agent` exposes the upstream CLI. See [fleet-prime](packages--fleet-prime) for the launcher's internals.

## Where to go next

- [Architecture](overview--architecture) — how the tiers fit together
- [Development workflow](how-to-contribute--development-workflow) — branches, commits, PR etiquette
- [Web interface guide](packages--web-app) — the client package tour
- [Glossary](overview--glossary) — vocabulary used across this wiki
