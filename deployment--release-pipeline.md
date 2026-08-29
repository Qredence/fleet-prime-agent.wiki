# Release pipeline

Active contributors: Zachary BENSALEM, Sebastian Müller, Seth Karten, kt

The release pipeline builds, smoke-tests, and publishes the packed
`@qredence/fleet-prime` launcher. It explicitly never publishes or rebuilds
the Prime Agent engine itself: the engine is a stock, checksum-pinned tarball
from the Qredence R2 mirror, recorded in `PRIME_AGENT_RUNTIME.json` (see
[Deployment](deployment)). The workflow states this in its header comment.

## Trigger

`.github/workflows/release-prime-agent.yml` runs on:

- Push of a tag matching `v[0-9]*` (for example `v0.2.0` or `v0.2.0-beta.1`).
- Manual `workflow_dispatch` with a required `version` input.

A leading `v` is stripped from either source, and the result must match
`^[0-9]+\.[0-9]+\.[0-9]+([.-][0-9A-Za-z.-]+)?$` or the run fails early.
Concurrency is grouped per ref with `cancel-in-progress: false`, so two
release runs for the same ref queue instead of killing each other. The
workflow-level permission is `contents: read`; only the publish job escalates
to `contents: write`.

## Jobs

### release-context — resolve release version

Validates the version string from the tag or dispatch input and exports it
as the `version` output for the other jobs. Timeout 5 minutes.

### build — build, pack, and smoke test

Timeout 45 minutes, ubuntu-latest. Steps in order:

1. Checkout with `persist-credentials: false`.
2. Setup pnpm 11.15.1 (no install), Node 22 with npm cache, pnpm store cache
   keyed on `web/pnpm-lock.yaml`.
3. Install system dependencies (`libcairo2-dev`, `libpango1.0-dev`,
   `libjpeg-dev`, `libgif-dev`, `librsvg2-dev`, `fd-find`, `ripgrep`, plus a
   `fdfind → fd` symlink) — the same set as `ci.yml`.
4. `npm ci`, then `pnpm install --dir web --frozen-lockfile`.
5. `npm run build` (which is `build:web:release`).
6. `npm run check` with `PRIME_RUNTIME_VERIFY_TARBALL=1`, so the runtime
   manifest check downloads the pinned tarball and verifies its SHA-256 and
   the lockfile's SHA-512 integrity field.
7. Stamp the version: `npm --prefix packages/fleet-prime version
   "${RELEASE_VERSION}" --no-git-tag-version --allow-same-version`.
8. Pack: `npm pack ./packages/fleet-prime --pack-destination dist-release`,
   then assert `dist-release/qredence-fleet-prime-<version>.tgz` exists.
9. Smoke test: `node scripts/check-web-release.mjs --package <tarball>`.
10. Generate `SHA256SUMS` next to the tarball and upload both as the
    `fleet-prime-<version>` workflow artifact (`if-no-files-found: error`).

### publish — publish GitHub release

Downloads the artifact and, using the workflow's `GH_TOKEN`:

- If release `v<version>` exists, uploads `dist-release/*` with `--clobber`.
- Otherwise creates the release with generated notes describing the two
  artifacts (tarball + SHA256SUMS) and a reminder that the runtime is the
  pinned stock tarball.
- Versions containing `-` (prerelease suffixes like `0.2.0-beta.1`) get the
  `--prerelease` flag.

No npm publish happens anywhere in this pipeline; distribution is GitHub
releases plus the R2 tarball mirror.

## Release build scripts

### scripts/build-web-release.mjs

Bundles the built TanStack Start output into the launcher package:

1. Requires `web/app/dist/server/server.js` and `web/app/dist/client/` to
   exist (run `pnpm --dir web --filter @prime-agent/web build` first).
2. Wipes and recreates `packages/fleet-prime/dist/web/`, copies the client
   tree to `dist/web/client/`.
3. esbuild-bundles the server entry: `bundle: true`, `format: esm`,
   `platform: node`, `target: node22`, `splitting: true`, output to
   `dist/web/server/`.
4. Externalizes everything that must resolve from the installed package's
   `node_modules` at runtime: all dependencies and optionalDependencies of
   `packages/fleet-prime/package.json` (the pinned tarballs: `prime-agent`,
   `@earendil-works/pi-agent-core`, `@earendil-works/pi-ai`, plus React 19),
   and native or otherwise unbundlable modules (`@mariozechner/clipboard`,
   `@silvia-odwyer/photon-node`, `debug`, `hosted-git-info`, `koffi`,
   `react`, `react-dom`, `use-sync-external-store`, `undici`, `zeromq`, with
   `/*` suffixes for subpath imports).
5. Copies `scripts/prime-agent-web-launcher.mjs` to `dist/web/launcher.mjs`.

The result is exactly what `npm pack` ships (the package's `files` list is
`bin` and `dist`).

### scripts/check-web-release.mjs

Release smoke test, also runnable as `npm run check:web:release`:

1. Takes `--package <tarball>` or falls back to an existing
   `qredence-fleet-prime-*.tgz` at the repo root or packs one fresh
   (after asserting `dist/web/launcher.mjs` was built).
2. Installs the tarball into a temp npm prefix with `npm install --global`
   (prefix-scoped, so nothing touches the real global install).
3. Asserts `bin/fleet-prime` and `bin/fleet-agent` exist, plus
   `dist/web/launcher.mjs` and `dist/web/server/server.js` inside the
   installed package.
4. Boots `fleet-prime --host 127.0.0.1 --port 0` in a temp workspace (60s
   startup timeout, waits for the `Fleet Prime interface: <url>` line).
5. Probes `GET /` (200), `GET /api/health` (`ok: true`),
   `GET /api/workspace/tree` (root must match the temp workspace via
   `realpath`), and one client JS asset found by recursive scan of
   `dist/web/client` (commit `135138f5a` made this scan recursive so assets
   nested under `assets/` or `brand/` are still detected).
6. Sends SIGTERM and requires a clean exit (code 143 or SIGTERM) and no
   `ERR_MODULE_NOT_FOUND` / `Cannot find package` in the captured output.

## Manual release steps (AGENTS.md)

The documented operator sequence for a Fleet release:

1. Upgrade the runtime pin if needed; then `npm install`, `pnpm --dir web
   install`, and `npm run check`.
2. `npm run build && npm run build:web:release && npm run release:pack`
   (the last is `npm pack ./packages/fleet-prime`).
3. Tag the repository; pushing the `v*` tag triggers the workflow above.
   Do not publish Prime Agent itself from Fleet.

## Changelog fragment gate

`.github/workflows/changelog-fragment.yml` runs on PRs to `main` (skipped for
bot authors and for PRs labeled `no-changelog`; PRs touching more than 3000
files must split or take the label). It requires that any change under
`packages/fleet-prime/src/` is accompanied by an added fragment at
`packages/fleet-prime/.changes/<name>.md` (direct children only, non-empty,
not `README.md`). `scripts/lib/changelog-fragments.mjs` provides the
fragment-to-release-section assembly used when cutting a changelog. Note that
the launcher package currently has no `src/` directory (only `bin/` and the
gitignored `dist/`), so this gate passes vacuously today; see
[Cleanup opportunities](cleanup-opportunities).

## Nightly sanity

`.github/workflows/nightly-sanity.yml` runs daily at 09:00 UTC and on
dispatch: the full `npm ci` + `pnpm install --dir web` + `npm run build` +
`npm run check` + `npm run test:web` sequence on ubuntu-latest with a 20
minute timeout. It catches dependency or toolchain drift between releases.

## CI parity

Both GitHub Actions (`.github/workflows/ci.yml`) and CircleCI
(`.circleci/config.yml`) run the same two validation paths on push/PR to
`main`:

- **build-check**: `npm run build` then `npm run check` (runtime manifest
  verification, Biome lint/format, installer static checks, rendering
  contract checks, web typechecks).
- **test-web**: `npm run build` then the web workspace vitest suites.
  CircleCI splits this into per-package test runs
  (`@prime-agent/web`, `@prime-agent/web-server`) with JUnit output and
  stores results/artifacts.

Each system has an aggregate gate job (`build-check-test` on GitHub,
`ci-success` on CircleCI). GitHub Actions additionally gates PRs with the
changelog fragment workflow; the release workflow only runs on tags or
dispatch.

## Related

- [Deployment](deployment) — installer, runtime pin, state locations
- [packages/fleet-prime](packages--fleet-prime) — what gets packed
- [How to contribute](how-to-contribute--patterns-and-conventions) —
  `npm run check` and the development loop
