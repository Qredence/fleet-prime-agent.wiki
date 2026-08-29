# Getting started

Active contributors: Zachary BENSALEM, kt

How to install, run, and validate Fleet Prime Agent from source or from the installer.

## Prerequisites

- Node.js >= 22.8.0 (root `package.json` `engines`)
- npm >= 11.10 (required for the `min-release-age` dependency policy to take effect)
- Git
- Python >= 3.10 for the managed IPython kernel
- pnpm is fetched automatically: the installer uses pnpm 11.15.1 and `web/pnpm-workspace.yaml` pins the workspace version. You do not need a global install for development if corepack/npm scripts are available, but `pnpm --dir web …` is the only supported invocation.

## Install from source (recommended for users)

```bash
git clone https://github.com/Qredence/fleet-prime-agent.git
cd fleet-prime-agent
./fleet-prime.sh install
```

The installer (`install.sh`) clones or reuses the checkout, runs `npm ci`, installs the web workspace with `pnpm install --dir web`, builds the production web bundle (`npm run build`), packs `@qredence/fleet-prime`, and links a `fleet-agent` shim into `~/.local/bin`. It deliberately never touches an existing `prime-agent` binary; both share `~/.prime/agent/` state (settings, sessions, kernel venv, logs). `scripts/check-source-installer.mjs` enforces this contract in CI.

## Start your workspace

```bash
cd /path/to/your/project
fleet-agent
```

Open the local URL printed by the launcher (default `http://127.0.0.1:3000`). First run: add a provider under **Settings → Providers** or run `/login`, then choose a model in the composer.

`fleet-agent agent <args>` forwards to the pinned stock CLI (`prime-agent/dist/bundle/cli.js`) if you want the TUI from the same installation; otherwise `fleet-agent` serves the web UI. The production host accepts loopback hosts only and rejects non-loopback `Host`/`Origin` headers (see `scripts/prime-agent-web-launcher.mjs`).

## Develop from source

Two package managers, strict separation:

```bash
npm ci                     # root workspace: fleet-prime launcher + tooling
pnpm install --dir web     # web workspace: app, server, design, protocol
pnpm --dir web --filter @prime-agent/web dev   # Vite dev server on :3000
```

Rules that matter:

- Always run pnpm with `--dir web`. Running pnpm at the repo root rewrites the root `node_modules` into a pnpm layout and drops stray `pnpm-workspace.yaml`/`pnpm-lock.yaml` files at the root; if that happens, delete those two files and re-run `npm install` at the root. Never commit them.
- Never `npm install` inside `web/`.
- Never run `npm run dev`, `npm run build`, or `npm test` at the root directly; use the named scripts below.

## Validation

```bash
npm run check
```

Runs, in order: `check:runtime` (pinned manifest vs lockfiles), Biome (lint + format, `--error-on-warnings`), `check:installer` (static source-installer checks), `check:rendering` (message-identity + OpenUI contract/render checks in web-design), and `check:web` (TypeScript across the web workspace). Fix everything, including warnings and infos, before committing. A husky pre-commit hook re-runs `npm run check` and restages formatted files.

Tests are not part of `check`:

```bash
cd web/server && pnpm exec vitest run src/__tests__/prime-bridge.test.ts
cd web/app && pnpm exec vitest run src/lib/pi/chat-stream-state.test.ts
pnpm --dir web test            # whole web workspace
```

Run tests from the package root, not the repo root. Use the web-server's deterministic test doubles (e.g. `web/server/src/connection-runtime.ts`); never real provider APIs or keys in tests.

## Useful scripts

| Command | Purpose |
| --- | --- |
| `npm run dev:web` | Vite dev server (alias for the pnpm dev command) |
| `npm run build` | `build:web:release`: build web/app with Vite, esbuild-bundle the server into `packages/fleet-prime/dist/web` |
| `npm run release:pack` | `npm pack ./packages/fleet-prime` |
| `npm run check:web:release` | Smoke-check the packed release bundle |
| `npm run check:browser-smoke` | Browser smoke entry check |

## Environment variables

- `VITE_FLEET_PI_CHAT_RUNTIME_URL` — point the browser at a remote runtime instead of the local server.
- `PRIME_BRIDGE_DEBUG=1` — verbose bridge logging on stderr.
- `PRIME_AGENT_SESSION_DIR` / `PRIME_AGENT_CODING_AGENT_SESSION_DIR` — override the session store (resolved by `web/server/src/daemon-runtime.ts`).
- `PRIME_AGENT_REPOSITORY_URL`, `PRIME_AGENT_REPOSITORY_REF`, `PRIME_AGENT_PNPM_VERSION`, `PRIME_AGENT_SHIM_DIR` — installer overrides.

## Next steps

- [Architecture](overview--architecture) for the system shape
- [Development workflow](how-to-contribute--development-workflow) for the contribution cycle
- [Web API](api--web-api) for the HTTP surface
