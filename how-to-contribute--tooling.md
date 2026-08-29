# Tooling

Active contributors: Mario Zechner, kt, Zachary BENSALEM, Armin Ronacher

This page inventories the build, lint, script, and CI tooling that keeps the repo consistent. For how these pieces fit into day-to-day work, see [Development workflow](how-to-contribute--development-workflow) and [Patterns and conventions](how-to-contribute--patterns-and-conventions).

## Build system: root npm scripts

All entry points live in `package.json` at the repo root. The root is an npm workspace (only `packages/fleet-prime`); the web stack is a separate pnpm workspace under `web/`, so several scripts delegate with `pnpm --dir web`.

| Script | Command | Purpose |
| --- | --- | --- |
| `check` | `check:runtime` → `biome check --write --error-on-warnings .` → `check:installer` → `check:rendering` → `check:web` | The single gate run before every commit. Order matters: the runtime pin is verified first, formatting and lint run before type checks. |
| `check:runtime` | `node scripts/check-prime-agent-runtime.mjs` | Verifies `PRIME_AGENT_RUNTIME.json` against dependency tarball URLs and the lockfile. |
| `check:installer` | `node scripts/check-source-installer.mjs --static` | Static checks on `install.sh` / `fleet-prime.sh`. |
| `check:rendering` | `pnpm --dir web --filter @prime-agent/web-design run check:message-identities && ... check:openui` | web/design contract checks (message-turn identity, OpenUI render). |
| `check:web` | `pnpm --dir web run typecheck` | Typecheck across the web workspace. |
| `build` | alias for `build:web:release` | |
| `build:web:release` | `pnpm --dir web --filter @prime-agent/web build && node scripts/build-web-release.mjs` | Builds the TanStack Start app, then esbuild-bundles the server into `packages/fleet-prime/dist/web`. |
| `release:pack` | `npm pack ./packages/fleet-prime` | Packs the launcher tarball. |
| `check:web:release` | `node scripts/check-web-release.mjs` | Smoke-tests a packed tarball: installs into a temp prefix, boots the bundled server, verifies `/`, `/api/health`, `/api/workspace/tree`, and client assets. |
| `check:browser-smoke` | `node scripts/check-browser-smoke.mjs` | esbuild smoke check that the browser entry bundles cleanly. |
| `test:web` / `test` | `pnpm --dir web test` | Vitest suites in `web/app` and `web/server`. Not part of `npm run check`. |
| `dev:web` | `pnpm --dir web --filter @prime-agent/web dev` | Local dev server. |
| `test:source-installer` | `node scripts/check-source-installer.mjs --smoke` | Live smoke test of the source installer. |

The release bundling in `scripts/build-web-release.mjs` uses esbuild (`format: "esm"`, `platform: "node"`, `target: "node22"`, splitting enabled). Everything in `packages/fleet-prime`'s dependencies and optionalDependencies is external, plus an explicit list: `prime-agent`, `@mariozechner/clipboard`, `@silvia-odwyer/photon-node`, `debug`, `hosted-git-info`, `koffi`, `react`/`react-dom` (and their subpaths), `use-sync-external-store`, `undici`, `zeromq`. It also copies `scripts/prime-agent-web-launcher.mjs` into the bundle as `launcher.mjs`. See [Release pipeline](deployment--release-pipeline) and [packages/fleet-prime](packages--fleet-prime).

## Vite config

`web/app/vite.config.ts` is short but opinionated:

- Dev server binds to loopback only (`host: "127.0.0.1"`, port 3000, `strictPort: false`), matching the local single-user security posture.
- `envDir` is pinned to the web app root so `.env` files resolve from `web/app`, not the repo root.
- `resolve.tsconfigPaths: true` keeps imports aligned with the workspace tsconfig paths.
- `server.fs.allow` widens file serving to `web/` and `packages/`; `.env` and `.env.local` are excluded from the watcher.
- `ssr.external` lists the runtime packages that must never be bundled into SSR output: `@earendil-works/pi-agent-core`, `@earendil-works/pi-ai`, `@earendil-works/pi-tui`, and `prime-agent`. These are engine-side and only `web/server` touches them.
- Plugin chain: `tailwindcss()` → `tanstackStart()` → `viteReact()`.

## Biome config

`biome.json` pins Biome 2.5.5 with the recommended preset. Formatting uses tabs with `indentWidth: 3` (unusual but deliberate) and `lineWidth: 120`. Notable linter overrides:

- Off: `style/noNonNullAssertion`, `style/useNodejsImportProtocol`, `suspicious/noExplicitAny`, `suspicious/noControlCharactersInRegex`, `suspicious/noEmptyInterface`, `complexity/useOptionalChain`, `correctness/noUnsafeOptionalChaining`.
- `style/useConst` is promoted to error.

`files.includes` covers `packages/*/src`, `packages/*/test`, and `web/*/src`, with negations for generated files (`routeTree.gen.ts`, `models.generated.ts`), `node_modules`, and agent worktrees. Two entries are stale leftovers: `packages/coding-agent/examples/**/*.ts` and `!packages/mom/data/**/*` reference directories deleted in the de-vendor migration (see [Cleanup opportunities](cleanup-opportunities)).

Because `check` runs `biome check --write`, the formatter rewrites files in place; the pre-commit hook restages them.

## react-doctor waivers

`doctor.config.jsonc` configures react-doctor for the web packages. Every waiver carries a dated rationale comment, so the file doubles as a record of accepted exceptions. Categories:

- **By-design library files** (waived 2026-08-11): `openui-library.tsx` and `charts.tsx` keep multiple components per file because the registry DSL and shared chart primitives are the point (`react-doctor/no-multi-component-file`).
- **False positives with evidence**: `effect-needs-cleanup` on `use-pi-chat.ts` and `use-proximity-hover.ts`, `no-loading-flag-reset-outside-finally` on `workspace-panel.tsx` and `use-oauth-login-flow.ts`, and `no-transition-all` on keyframe-only utilities (`composer.tsx`, `reasoning-panel.tsx`, `thinking-indicator.tsx`, `tool-timeline.tsx`). Each cites the line range proving teardown or cancellation.
- **Intentional architecture exceptions**: controlled/uncontrolled state patterns (`workspace-panel.tsx`, `agent-activity`, sidebar lifecycle effects), render-prop children in the sidebar contract, composite array-index keys in OpenUI lists, and static imports at the OpenUI render-harness boundary where `React.lazy` would suspend (`prefer-dynamic-import`).
- **Reserved public surface**: `deslop/unused-export` and `deslop/unused-file` waivers keep package-addressable components (message turns, pickers, motion primitives) that the current app route does not import yet.

New waivers should follow the same convention: date, classification (false positive vs intentional), and line-level evidence.

## scripts/ inventory

`scripts/` mixes active release tooling with vendored-era leftovers that still reference deleted paths.

**Active** (wired into npm scripts, CI, or the release bundle):

| Script | Used by |
| --- | --- |
| `scripts/check-prime-agent-runtime.mjs` | `check:runtime` |
| `scripts/check-source-installer.mjs` | `check:installer`, `test:source-installer` |
| `scripts/build-web-release.mjs` | `build:web:release` |
| `scripts/check-web-release.mjs` | `check:web:release` |
| `scripts/check-browser-smoke.mjs` | `check:browser-smoke` |
| `scripts/prime-agent-web-launcher.mjs` | Copied into the release bundle as `launcher.mjs`; loopback-only production host |
| `scripts/install-shim-test.sh` | Shim installer smoke test (`~/.local/bin/fleet-agent` preserved alongside `prime-agent`) |
| `scripts/boot-bench.mjs`, `scripts/bench-daemon-startup.mjs`, `scripts/bench-attach-bytes.mjs` | Manual benchmarks (kernel boot fan-out, daemon startup, attach bytes); no deleted-path references |

**Stale** (broken references to paths deleted in the de-vendor migration; see [Cleanup opportunities](cleanup-opportunities)):

| Script | Broken reference |
| --- | --- |
| `scripts/sync-upstream.mjs` | Reads the deleted root `UPSTREAM` manifest; diffs `packages/coding-agent`, `prime-agent-runtime/` |
| `scripts/build-binaries.sh` | Builds into `packages/coding-agent/binaries/` |
| `scripts/profile-coding-agent-node.mjs` | Profiles `packages/coding-agent`, builds `packages/tui`, `packages/ai`, `packages/agent` |
| `scripts/setup-kernel-venv.sh` | Runs `packages/coding-agent/src/core/kernel/bootstrap-cli.ts` |
| `scripts/session-transcripts.ts` | Imports from `../packages/coding-agent/src/core/session-manager.js` |
| `scripts/read-tool-stats.mjs` | Defaults to `packages/coding-agent/src/core/tools/read.ts` |
| `scripts/session-context-stats.mjs` | Defaults to `packages/ai/src/models.generated.ts` |

**Unwired utilities** (no deleted-path references, but no npm script or CI job invokes them): `scripts/cost.ts`, `scripts/stats.ts`, `scripts/tool-stats.ts`, `scripts/edit-tool-stats.mjs` — all analyze session logs under `~/.pi/agent/sessions`; `scripts/sync-versions.js` — lockstep version sync from the multi-package monorepo era; `scripts/render-logo.py` — renders the butterfly SVG logo to ASCII (still functional, assets exist).

## CI tooling

Two CI systems run side by side.

GitHub Actions (`.github/workflows/`):

- `ci.yml` — `build-check` and `test-web` jobs on push and PR to main; Node 22, pnpm 11.15.1, actions pinned by SHA.
- `nightly-sanity.yml` — scheduled (`0 9 * * *`) sanity run.
- `release-prime-agent.yml` — manual `workflow_dispatch` release that takes a version input (e.g. `0.2.0-beta.1`); see [Release pipeline](deployment--release-pipeline).
- `changelog-fragment.yml` — PR check for changelog fragments.
- `upstream-sync.yml` — **stale**: reads the deleted `UPSTREAM` manifest, invokes `scripts/sync-upstream.mjs`, and stages `packages` and `prime-agent-runtime`. It predates the pinned-tarball model and will fail if triggered.

CircleCI (`.circleci/config.yml`) mirrors the main gate with `build-check`, `test-web`, and a `ci-success` aggregator job, installing system dependencies, pnpm, root npm deps, and web deps in order.

## QA skill setup

`.factory/skills/` holds the QA automation skills: `qa` (router), `qa-cli`, `qa-tui`, and `qa-web-app`. Only `qa-web-app` targets code that still exists. The routing config `.factory/skills/qa/config.yaml` (and `.install-progress.yaml`) maps `path_patterns` to the deleted `packages/coding-agent/src/cli/**` and `packages/tui/**`, and `qa-cli` / `qa-tui` SKILL.md files instruct building binaries from those packages. CLI/TUI surface now belongs to the upstream engine, so these skills and their config need rerouting or removal.

## Husky pre-commit

`.husky/pre-commit` (installed via the `prepare` script) records the staged file list, runs the full `npm run check` gate, aborts the commit on failure, then restages every previously staged file that still exists so `biome check --write` formatting changes are not lost. Commits therefore always land with the check chain green; there is no bypass flag in use.
