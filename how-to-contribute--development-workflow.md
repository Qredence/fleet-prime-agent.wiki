# Development workflow

Active contributors: Mario Zechner, kt, Zachary BENSALEM, Armin Ronacher

The branch-to-PR cycle: install, develop, verify, test, merge. Process rules (one logical change, review expectations, parallel-agent git rules) are in [How to contribute](how-to-contribute); code style in [Patterns and conventions](how-to-contribute--patterns-and-conventions).

## The cycle

1. Fork, clone, branch off `main`.
2. Install: `npm ci` at the repo root, then `pnpm install --dir web`.
3. Start the dev server: `npm run dev:web`.
4. Code. Keep changes scoped: `web/server` is the only package allowed to import `prime-agent`; browser changes go through `web/protocol` types.
5. Verify: `npm run check` (does not run tests).
6. Run the focused tests for what you touched, from the package root (see [Testing](how-to-contribute--testing)).
7. Push and open a PR into `main` with the template checklist completed.

## Two package managers

The repo deliberately splits package management:

| Workspace | Manager | Command | Lockfile |
| --- | --- | --- | --- |
| Repo root (`packages/fleet-prime`) | npm | `npm install` / `npm ci` | `package-lock.json` |
| `web/` (app, server, design, protocol) | pnpm 11.15.1 | `pnpm install --dir web` | `web/pnpm-lock.yaml` |

Hard rules from `AGENTS.md`:

- Never run `npm install` inside `web/`.
- Never run pnpm at the repo root. pnpm 11 settings live in `web/pnpm-workspace.yaml`, not in a root `.npmrc`.
- Always pass `--dir web` (or `pnpm --dir web <script>`).

### The root-pnpm footgun

Running pnpm at the repo root rewrites `node_modules` to a pnpm layout and drops a stray `pnpm-workspace.yaml` (with placeholder `allowBuilds` values) plus a `pnpm-lock.yaml` at the root. If this happens:

1. Delete those two root files (`pnpm-workspace.yaml`, `pnpm-lock.yaml`).
2. Re-run `npm install` at the root to restore the npm layout.
3. Never commit either file.

## Dev server

`npm run dev:web` runs `pnpm --dir web --filter @prime-agent/web dev`, which is `vite dev --port 3000` in `web/app`. The Vite config (`web/app/vite.config.ts`) binds to `127.0.0.1` with `strictPort: false`, so a busy port just picks the next one.

TanStack Start runs server routes in-process, and Vite SSR HMR does full module restarts when server files change. Long-lived state would be destroyed by those restarts, so the singletons are pinned on `globalThis`:

- `PrimeBridge` in `web/server/src/singleton.ts` (sessions, ring buffers, pending dialogs, NDJSON listeners).
- `PrimeConfig` in `web/server/src/prime-config.ts` (auth storage, model registry, per-cwd settings, project registry).

When HMR appears to drop bridge state, that pinning is the first thing to check; rationale and debugging notes are in [Debugging](how-to-contribute--debugging). `AGENTS.md` bans `npm run dev`, `npm run build`, and `npm test` at the repo root for day-to-day work. There is no root `dev` script (the dev server is `npm run dev:web`), root `build` runs the full release chain (Vite build + esbuild bundling, see [Tooling](how-to-contribute--tooling)), and root `test` delegates to the whole web workspace.

## Verification: `npm run check`

`npm run check` is the single verification entry point. It runs, in order:

1. `npm run check:runtime` — `node scripts/check-prime-agent-runtime.mjs`. Verifies `PRIME_AGENT_RUNTIME.json` against the `prime-agent` pins in `packages/fleet-prime/package.json`, `web/server/package.json`, `package-lock.json`, and `web/pnpm-lock.yaml`. With `PRIME_RUNTIME_VERIFY_TARBALL=1` it also downloads the tarball and re-checks the SHA-256.
2. `biome check --write --error-on-warnings .` — format and lint with autofix; warnings fail. The pre-commit hook restages files Biome rewrites (below).
3. `npm run check:installer` — `node scripts/check-source-installer.mjs --static`, static checks over `install.sh` and `fleet-prime.sh`.
4. `npm run check:rendering` — design contract checks without a browser: `check:message-identities` and `check:openui` in `web/design` (see [Testing](how-to-contribute--testing)).
5. `npm run check:web` — `pnpm --dir web run typecheck`, i.e. `tsc --noEmit` in every web workspace package.

`npm run check` does not run tests. Fix all errors, warnings, and infos it reports before committing. After documentation-only changes it is not required.

## Pre-commit hook

`.husky/pre-commit` (installed via `npm run prepare` → husky) snapshots the staged file list, runs `npm run check`, fails the commit on any error, and then restages the previously staged files so Biome's in-place formatting changes make it into the commit. `git commit --no-verify` is forbidden by `AGENTS.md`.

## What CI runs

### GitHub Actions (`.github/workflows/`)

| Workflow | Trigger | Jobs |
| --- | --- | --- |
| `ci.yml` | push/PR to `main` | `build-check` (`npm ci`, `pnpm install --dir web --frozen-lockfile`, `npm run build`, `npm run check`), `test-web` (same install + `npm run test:web`), `build-check-test` gate |
| `changelog-fragment.yml` | PR opened/synced/labeled | changelog fragment gate (below) |
| `nightly-sanity.yml` | cron `0 9 * * *` + manual | build + check + full web test suite |
| `release-prime-agent.yml` | `v*` tag push or manual version input | tag-driven release (below) |
| `upstream-sync.yml` | cron + manual | stale: references the deleted `UPSTREAM` manifest and vendored paths from before the de-vendor migration |

The `build-check-test` job runs with `if: always()` and fails unless both `build-check` and `test-web` succeeded; it is the required status gate. All CI jobs run on Node 22 with pnpm 11.15.1 and install system packages first (`libcairo2-dev`, `libpango1.0-dev`, `libjpeg-dev`, `libgif-dev`, `librsvg2-dev`, `fd-find`, `ripgrep`, with a `fd` symlink for the Debian `fdfind` binary).

### CircleCI (`.circleci/config.yml`)

Runs in parallel on the `cimg/node:22.23.2` executor:

- `build-check` — `npm run build` then `npm run check`.
- `test-web` — `npm run build`, then `pnpm --dir web --filter @prime-agent/web run test` and `pnpm --dir web --filter @prime-agent/web-server run test` separately, each with a junit reporter writing to `test-results/` (stored as test results and artifacts).
- `ci-success` — gate job that requires both.

The CircleCI `ci` workflow skips scheduled triggers.

## Changelog fragment gate

`changelog-fragment.yml` runs on every non-bot PR into `main`:

- If the PR changes files under `packages/fleet-prime/src/`, it must add a new fragment: `packages/fleet-prime/.changes/<branch-slug>.md` (a direct child of `.changes/`, non-empty, not `README.md`), e.g. `- Fixed the frobnicator dropping input on resize.` Release tooling (`scripts/lib/changelog-fragments.mjs`) folds fragments into versioned `CHANGELOG.md` sections.
- Otherwise apply the `no-changelog` label to opt out. PRs touching more than 3000 files fail outright unless labeled.
- Only `fleet-prime` is in the watched package list today; `web/` changes are summarized in the PR description and release notes instead (`AGENTS.md`: do not add changelog fragments to copied upstream directories).

The PR template additionally asks for a `[Unreleased]` entry in each affected package CHANGELOG; for `packages/fleet-prime` the fragment file is what CI actually enforces.

## Dependency policy

- `.npmrc` sets `min-release-age=7`: npm never resolves to versions published less than 7 days ago. Enforcement requires npm >= 11.10 (older npm silently ignores the setting). Already-locked versions and `npm ci` are unaffected.
- Urgent security patches younger than 7 days: `npm install --min-release-age=0 <pkg>` explicitly.
- `.github/dependabot.yml` uses a matching `cooldown: default-days: 7` for the root npm ecosystem, `/web`, and GitHub Actions. Security-advisory PRs are exempt from cooldown. Several engine-managed dependencies (`@anthropic-ai/sdk`, `@google/genai`, `@mistralai/mistralai`, `chalk`, `esbuild`) are ignored at root because they belong to the pinned runtime. Per-directory entries for the deleted vendored packages (`/packages/ai`, `/packages/agent`, `/packages/tui`, `/packages/coding-agent`) are stale leftovers with `open-pull-requests-limit: 0`.
- Never bypass the age gate for routine updates.

## Upstream runtime upgrades

The engine is consumed as a stock, checksum-pinned tarball; upgrades are explicit dependency updates, never patches in this repo (`AGENTS.md`). Procedure:

1. Update `PRIME_AGENT_RUNTIME.json` (`package`, `version`, `tarball`, `sha256`).
2. Update the matching `prime-agent` dependency URLs (and the `@earendil-works/pi-agent-core` / `@earendil-works/pi-ai` sibling tarballs) in `packages/fleet-prime/package.json` and `web/server/package.json`.
3. `npm install` at the root and `pnpm --dir web install`.
4. `node scripts/check-prime-agent-runtime.mjs` — catches any manifest/lockfile drift.
5. Web typechecks (`npm run check:web`) and the adapter parity tests: `daemon-runtime.test.ts`, `prime-bridge.test.ts`, `event-mapper.test.ts`, `fleet-contract.test.ts` in `web/server/src/__tests__/`.
6. Review changes to the public runtime APIs consumed by `web/server` and to the daemon protocol against `web/docs/architecture/fleet-adapter-contract-v1.md` before merging. If the protocol or schema revision changed, update `web/server` and run the daemon-runtime and bridge parity tests in the same PR.

Engine behavior changes (providers, models, daemon protocol, CLI) are developed in `PrimeIntellect-ai/prime-agent` and picked up here via the pin.

## PR merge flow

From `AGENTS.md` (this repo works with agent assistants as first-class contributors):

- Analyze PRs without pulling them locally first.
- Work happens in feature branches until the change matches requirements. Never merge PRs yourself; maintainers merge.
- The approved merge flow when acting on a user's behalf: create a feature branch, pull the PR, rebase on `main`, apply adjustments, commit, merge into `main`, push, close the PR, and leave a comment in the user's tone.
- Commit message style follows recent history: conventional prefixes (`fix(web):`, `feat(web-server):`, `chore(deps):`), no emojis, and `fixes #N` / `closes #N` to close linked issues.

## Release flow

Fleet release = web product plus the packed CLI artifact (`AGENTS.md` "Releasing"):

1. Upgrade the runtime pin if needed; `npm install`, `pnpm --dir web install`, `npm run check`.
2. `npm run build` (which is `build:web:release`: Vite build of `web/app` plus the esbuild release bundling in `scripts/build-web-release.mjs`) and `npm run release:pack` (`npm pack ./packages/fleet-prime`).
3. Tag the repository. Never publish the upstream Prime Agent from Fleet.

`.github/workflows/release-prime-agent.yml` automates the rest on a `v*` tag push (or manual `workflow_dispatch` with a semver input):

- `release-context` validates the version string (strips a leading `v`).
- `build` installs both workspaces, runs `npm run build`, runs `npm run check` with `PRIME_RUNTIME_VERIFY_TARBALL=1`, stamps `packages/fleet-prime` with the release version, packs `qredence-fleet-prime-<version>.tgz` into `dist-release/`, smoke-tests the tarball with `node scripts/check-web-release.mjs --package …`, writes `SHA256SUMS`, and uploads both as an artifact.
- `publish` downloads the artifact and creates (or updates) the GitHub release via `gh`, marking `-` suffixed versions as prereleases.

Tooling details for each script in this chain are in [Tooling](how-to-contribute--tooling).

## See also

- [How to contribute](how-to-contribute) — issue pickup, review, parallel-agent git rules
- [Testing](how-to-contribute--testing) — how to run the suites CI runs
- [Debugging](how-to-contribute--debugging) — when the dev server or daemon misbehaves
- [Runtime pin and launcher](packages--fleet-prime), [Web API](api--web-api), [Daemon protocol](api--daemon-protocol)
