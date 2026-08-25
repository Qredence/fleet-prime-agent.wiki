# Getting started

Prerequisites, install, run, and validate. Commands here mirror `README.md` and `AGENTS.md`; where they differ, the repo rules in `AGENTS.md` win.

## Prerequisites

- Node.js >= 22.8.0
- npm >= 11.10 (needed for the 7-day dependency cooldown via `.npmrc` `min-release-age=7`)
- pnpm 11 (the installer bootstraps it if missing)
- Git
- Python >= 3.10 with `uv`, for the managed IPython kernel

## Install

```bash
git clone https://github.com/Qredence/fleet-prime-agent.git
cd fleet-prime-agent
./fleet-prime.sh install
```

The installer (`install.sh`) runs `npm ci` at the root, builds the engine packages, installs the web workspace with pnpm, and links the `fleet-prime` and `prime-agent` commands globally.

Manual equivalent:

```bash
npm install
pnpm install --dir web
```

Never run plain `pnpm install` at the repo root or `npm install` inside `web/`. Running pnpm at the root rewrites the npm layout and breaks the workspace links; if it happens, delete the stray root `pnpm-workspace.yaml` and `pnpm-lock.yaml`, then re-run `npm install`.

## Run

Web interface, from any project directory you want the agent to work in:

```bash
cd /path/to/your/project
fleet-prime            # serves on 127.0.0.1:3000
fleet-prime --port 3001 --host 0.0.0.0   # overrides supported
```

Terminal UI:

```bash
prime-agent
```

On first use, add a provider under Settings → Providers (or `/login`) and pick a model in the composer.

## Develop from source

```bash
npm ci
pnpm install --dir web
pnpm --dir web --filter @prime-agent/web dev    # or: npm run dev:web
```

## Validate

After any code change:

```bash
npm run check
```

This chains: upstream-verify → biome → tsgo typecheck → installer checks → browser smoke → rendering contract checks → web typecheck. It does not run tests.

Focused tests, from the package root:

```bash
cd packages/coding-agent
npx tsx ../../node_modules/vitest/dist/cli.js --run test/specific.test.ts
```

Web tests: `pnpm --dir web test`.

## Build and release

```bash
npm run build                 # engine bundles
npm run build:web:release     # web production build + release assembly
npm run release:pack          # packed release artifact
```

Releases tag this repo; vendored `@earendil-works/*` packages are never published locally (see [Deployment](deployment)).

## Key source files

| File | Purpose |
| --- | --- |
| `install.sh` | Source installer invoked by `fleet-prime.sh install` |
| `fleet-prime.sh` | Launcher: install command and web dev server |
| `.npmrc` | Dependency freshness policy |
| `package.json` | Root scripts including `check`, build, release |

## Related pages

- [How to contribute](how-to-contribute) — day-to-day workflow
- [Testing](how-to-contribute--testing) — test layout and harnesses
