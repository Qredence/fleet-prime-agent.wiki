# Toolchain

Active contributors: Mario Zechner, Zachary BENSALEM, kt

## Workspace and package manager

pnpm 11 workspace (`packageManager: pnpm@11.15.1`), Node >= 22.12, five packages — `packages/fleet-prime`, `web/app`, `web/design`, `web/protocol`, `web/server` — resolved through the single root `pnpm-lock.yaml`. Repo-root installs are `pnpm install` only. Running `npm install` at the root drops a `package-lock.json` and rewrites `node_modules` to an npm layout; recovery is documented in `docs/guides/web-interface.md`: delete `package-lock.json` and `node_modules`, re-run `pnpm install`, and never commit a `package-lock.json`.

## Lint, format, and typecheck

Biome 2.5.5 handles lint and formatting in one pass (`biome.json`: recommended preset, tabs, width 120, scoped file globs), run as `biome check --write --error-on-warnings .` inside `pnpm run check`. Typechecking is `tsc --noEmit` per package (`check:web`), on TypeScript 7 with the native preview at the root.

## Build stack

- `web/app`: Vite 8 on the rolldown bundler, Tailwind 4, and TanStack Start/Router/Query for routing and chat state. `rolldown` is pinned to 1.2.4 in `pnpm-workspace.yaml` — 1.2.5 re-chunks the client graph and trips the bundle contract (see [debugging](how-to-contribute--debugging)).
- Release server bundle: esbuild 0.28.1 (`scripts/build-web-release.mjs`) bundles the built server entry into `packages/fleet-prime/dist/web/server`, with the pinned dependencies (`prime-agent`, `zeromq`, `react`, ...) marked external.
- `pnpm run build` = `build:web:release`: web build + `check:bundle` + bundling into `packages/fleet-prime/dist/web`. Reserved for authorized release builds; CI and the release pipeline run it.

## Test tooling

Vitest 4 with happy-dom (client) and plain node (server), `@testing-library/react`, `@vitest/coverage-v8`; Playwright 1.62 for the smoke specs in `web/app/playwright/`. See [testing](how-to-contribute--testing) for how to run them.

## Dependency policy automation

- **7-day minimum release age**: `minimumReleaseAge: 10080` in `pnpm-workspace.yaml`; `.github/dependabot.yml` mirrors it with `cooldown: default-days: 7` on weekly npm and github-actions updates (5 open PRs max). Security-advisory PRs are exempt from the cooldown by Dependabot design, so CVE fixes still arrive promptly. An urgent patch younger than 7 days installs explicitly with `pnpm install --config.minimum-release-age=0 <pkg>`.
- **Trust policy**: `trustPolicy: no-downgrade`, with documented `trustPolicyExclude` entries (`@pierre/theme@2.0.0`, `semver@5.7.2`/`6.3.1`, `undici-types@6.21.0`) and `blockExoticSubdeps: false` because the upstream runtime declares its own pinned R2 tarball subdeps.
- **Overrides** carry the "why" comment: `rolldown: 1.2.4`, `cytoscape: 3.34.0` (provenance downgrade), `shiki: 4.4.2` (type unification), security pins for `rimraf`, `nanoid`, `shell-quote`.
- **`allowBuilds`** whitelists install scripts (esbuild, zeromq, `@biomejs/biome`, `@typescript/native-preview`, the prime-agent tarball; explicitly false for koffi, protobufjs, `@google/genai`).

## CI split: GitHub Actions and CircleCI

Both systems run the same validation on pushes and PRs to `main`, on Node 22 / pnpm 11.15.1:

- **GitHub Actions**: `ci.yml` (Build and check; Test (web)), `nightly-sanity.yml` daily, `changelog-fragment.yml` on PRs.
- **CircleCI** (`.circleci/config.yml`): `ci` workflow (build-check, test-web with junit output for both `@prime-agent/web` and `@prime-agent/web-server`, ci-success); `release` workflow on `v*` tags only.

Releases are CircleCI-only since PR #100 removed the GitHub Actions release workflow: trusted publishing (CircleCI OIDC exchanged for a short-lived `NPM_ID_TOKEN`, npm >= 11.5.1), tarball smoke test, SHA256SUMS, and the GitHub release via the `github-release` context. Provenance attestations are not supported from CircleCI — a documented trade-off. See [release pipeline](deployment--release-pipeline).

## scripts/ inventory

| Script | Purpose |
| --- | --- |
| `scripts/build-web-release.mjs` | Bundle the built web app into `packages/fleet-prime/dist/web`: client copy, esbuild server bundle, launcher. |
| `scripts/check-web-release.mjs` | Release smoke: pack → isolated install → boot → HTTP checks; used by the CircleCI release job with `--package`. |
| `scripts/check-prime-agent-runtime.mjs` | Validate `PRIME_AGENT_RUNTIME.json` cross-checks; optional tarball hash verification via `PRIME_RUNTIME_VERIFY_TARBALL=1`. |
| `scripts/publish-github-release.mjs` | Create the GitHub release and upload the tarball plus SHA256SUMS (CircleCI `github-release` context). |
| `scripts/prime-agent-web-launcher.mjs` | Loopback-only static + HTTP launcher; copied to `dist/web/launcher.mjs`, accepts `--host`/`--port`. |
| `scripts/check-source-installer.mjs` | `install.sh` checks: `--static` inside `pnpm run check`, `--smoke` via `test:source-installer`. |
| `scripts/install-shim-test.sh` | Exercises the `fleet-agent` shim installed by the source installer. |
| `scripts/check-browser-smoke.mjs` / `browser-smoke-entry.ts` | Browser smoke harness. |
| `scripts/sync-versions.js` | Version sync across packages. |
| `scripts/bench-attach-bytes.mjs`, `bench-daemon-startup.mjs`, `boot-bench.mjs` | Daemon attach/startup and boot benchmarks. |
| `scripts/cost.ts`, `stats.ts`, `tool-stats.ts`, `edit-tool-stats.mjs`, `read-tool-stats.mjs`, `session-context-stats.mjs`, `session-transcripts.ts` | Session, token, and tool telemetry analysis over saved sessions. |
| `scripts/profile-coding-agent-node.mjs` | Node profiling harness for the coding agent. |
| `scripts/setup-kernel-venv.sh` | Provision the managed IPython kernel virtualenv. |
| `scripts/render-logo.py` | Render the logo asset. |

## Support tooling

- `doctor.config.jsonc` — react.doctor scan configuration: ignore globs and per-file rule waivers, each with its rationale (see [debugging](how-to-contribute--debugging)).
- `install.sh` — source installer: verifies or clones the checkout, installs with `pnpm install --frozen-lockfile` (system pnpm 11, or ephemeral `pnpm@11.15.1` through `npm exec`), runs `pnpm run build`, and writes the `fleet-agent` shim to `~/.local/bin`. Overridable via `PRIME_AGENT_REPOSITORY_URL`, `PRIME_AGENT_REPOSITORY_REF`, `PRIME_AGENT_PNPM_VERSION`, `PRIME_AGENT_SHIM_DIR`.
- `fleet-prime.sh` — symlink-resolving wrapper: `fleet-prime install` execs `install.sh`; anything else execs `packages/fleet-prime/bin/fleet-prime.mjs`, which runs `fleet-agent agent` (the upstream CLI), the production launcher, or vite dev in a source checkout, forwarding `PRIME_AGENT_WORKSPACE_ROOT`.
