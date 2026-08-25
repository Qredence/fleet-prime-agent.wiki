# Release pipeline

How a `v*` tag becomes published artifacts, plus the CI and automation around it. The documented manual sequence is:

```bash
npm run build && npm run build:web:release && npm run release:pack
```

In CI that same sequence runs inside `.github/workflows/release-prime-agent.yml`, followed by a smoke test and publication to Qredence R2 and GitHub Releases. Releases are always tagged on **this** repository; the vendored `@earendil-works/*` engine packages are never published locally.

## Release flow at a glance

```mermaid
graph TD
    Tag["Push tag v* (or workflow_dispatch)"] --> RC["release-context<br/>version, channel, build_ref"]
    RC --> B["build<br/>deps + npm run build<br/>+ build:web:release + check"]
    B --> Pack["npm run release:pack<br/>(pack-prime-agent-release.mjs)"]
    Pack --> Smoke["check-web-release.mjs<br/>install + boot + probe"]
    Smoke --> Art["Upload artifact<br/>prime-agent-&lt;channel&gt;"]
    Art --> P["publish<br/>render installers, upload R2,<br/>GitHub Release for stable"]
    P --> R2["R2: releases/v&lt;version&gt;/, latest.json or beta.json,<br/>channel pointer, install.sh / install-beta.sh"]
```

## `.github/workflows/release-prime-agent.yml`

Triggers on pushed tags matching `v*` and on `workflow_dispatch` with inputs `release_tag` and `channel` (`stable` | `beta`). Concurrency group `release-prime-agent` never cancels in-progress releases.

### Job: `release-context`

Resolves three outputs from a checkout with full history (`fetch-depth: 0`, `fetch-tags: true`):

- **Tag push**: strips the leading `v` off `github.ref_name` for `version`; `channel=stable`; `build_ref` is the tag name.
- **`workflow_dispatch`**: `version` is the input tag minus `v`; `channel` comes from the input; `build_ref` is the triggering commit SHA.
- Anything else exits with `Releases must run from a v* tag or workflow_dispatch.`

Validation: `version` must match `^[0-9]+\.[0-9]+\.[0-9]+([.-][0-9A-Za-z.-]+)?$` and channel must be exactly `stable` or `beta`.

### Job: `build`

Needs `release-context`. Checks out `$BUILD_REF`, sets up pnpm 11.15.1 and Node 22 (npm cache), installs system libraries (`libcairo2-dev libpango1.0-dev libjpeg-dev libgif-dev librsvg2-dev fd-find ripgrep`, plus symlinking `fdfind` as `fd`), then:

1. `npm ci`
2. `pnpm install --dir web --frozen-lockfile`
3. `npm run build`
4. `npm run build:web:release` — web production build plus `scripts/build-web-release.mjs` assembly
5. `npm run check` — the full gate (upstream verify, biome, tsgo, installer/browser-smoke/rendering/web checks) must pass before packing
6. `npm run release:pack -- --channel "$RELEASE_CHANNEL" --version "$RELEASE_VERSION" --base-url "$PRIME_AGENT_DOWNLOAD_BASE_URL" --out-dir "packages/coding-agent/release/$RELEASE_CHANNEL"` where the base URL is the repo variable `vars.R2_PUBLIC_BASE_URL` (the step fails fast if unset)
7. Smoke test via `node scripts/check-web-release.mjs --package-dir ... --artifacts-dir ...` (below)
8. Uploads everything under `artifacts/*` as the GitHub artifact `prime-agent-${{ channel }}` with `if-no-files-found: error`.

### Job: `publish`

Needs both jobs; checks out `$BUILD_REF` again and downloads the `prime-agent-$CHANNEL` artifact into `release-artifacts`.

- **Prepare installer**: a Node heredoc reads the repo's source `install.sh` and renders two variants by replacing the placeholder strings:
  - `__PRIME_AGENT_DOWNLOAD_BASE_URL__` -> `vars.R2_PUBLIC_BASE_URL` (trailing slash stripped)
  - `__PRIME_AGENT_DEFAULT_RELEASE_CHANNEL__` -> `stable` into `/tmp/prime-agent-install.sh`, `beta` into `/tmp/prime-agent-install-beta.sh`
  The source installer contains none of these strings (enforced by `check-source-installer.mjs --static`); they exist only after rendering.
- **Publish artifacts to Qredence R2**: verifies `prime-agent-$VERSION.tgz`, `SHA256SUMS`, `$CHANNEL`, and `latest.json`/`beta.json` exist, then uploads with the AWS CLI against `secrets.R2_BUCKET` / `secrets.R2_ENDPOINT_URL`:
  - `*.tgz` and `SHA256SUMS` under `releases/v$VERSION/` with `cache-control 'public, max-age=31536000, immutable'`
  - `latest.json` for stable (or `beta.json` for beta) at the bucket root, `cache-control no-cache`
  - the bare channel pointer file `$CHANNEL` at the bucket root, `no-cache`
  - the rendered installer: `install.sh` for stable, `install-beta.sh` for beta, `no-cache`
- **Create GitHub release for stable builds** (`if: env.CHANNEL == 'stable'`): uploads all artifacts with `gh release upload --clobber` if the release exists, otherwise creates it with `--generate-notes`. Beta releases do not get a GitHub Release.

## Web release assembly

`scripts/build-web-release.mjs` turns the TanStack Start build output into an embeddable runtime:

1. Requires `web/app/dist/server/server.js` and `web/app/dist/client/` to exist, else errors `Missing web build output. Run pnpm --dir web --filter @prime-agent/web build first.`
2. Wipes and recreates `packages/coding-agent/dist/web/`.
3. Copies `client/` verbatim.
4. esbuild-bundles the server entry to `dist/web/server/` (ESM, node22 target, code splitting), marking every dependency of `packages/coding-agent/package.json` external plus an explicit native/heavy list (`koffi`, `zeromq`, `@earendil-works/pi-*`, `react*`, `undici`, ...). Externals resolve through the normal `node_modules` tree at install time instead of being bundled.
5. Copies `scripts/prime-agent-web-launcher.mjs` to `dist/web/launcher.mjs` — the loopback-only HTTP front (static files from `client/`, everything else proxied to the bundled server's `fetch` handler).

`scripts/check-web-release.mjs` is the consumer-side proof. With `--package-dir` / `--artifacts-dir` defaulting to `packages/coding-agent/release/{packages/coding-agent,artifacts}` it:

- Verifies every entry of `SHA256SUMS` matches the tarball bytes.
- Asserts the packaged layout: `dist/web/launcher.mjs`, `dist/web/server/server.js`, `dist/web/client` present; any `web/node_modules` inside the package is a hard error.
- Re-packs the staged support packages (`ai` -> `prime-agent-ai`, `tui` -> `prime-agent-tui`, `agent` -> `prime-agent-core`) locally so the http-URL dependencies can be rewritten to `file:` paths, then `npm pack`s the public package.
- Installs that tarball globally under a temp prefix, finds the linked `fleet-prime` bin, confirms no dependence on `web/node_modules`, then boots it with `--host 127.0.0.1 --port 0` in a scratch workspace and probes: root page 200, `/api/health` returns `{ ok: true }`, `/api/workspace/tree` reports the scratch workspace, one client JS asset serves 200, and stderr shows no parse5/module-interop errors.

Run standalone anytime as `npm run check:web:release`.

## Artifact contents

`scripts/pack-prime-agent-release.mjs` (invoked as `npm run release:pack`) stages four packages and packs them with `npm pack`:

| Staged dir | Published name | Tarball |
| --- | --- | --- |
| `packages/coding-agent` | `prime-agent` | `prime-agent-<version>.tgz` |
| `packages/agent` | source name, branded artifact | `prime-agent-core-<version>.tgz` |
| `packages/tui` | source name, branded artifact | `prime-agent-tui-<version>.tgz` |
| `packages/ai` | source name, branded artifact | `prime-agent-ai-<version>.tgz` |

Details worth knowing:

- Internal dependencies between the four keep their *source* package names so compiled imports still resolve, but their version ranges are rewritten to absolute tarball URLs `<base-url>/releases/v<version>/<file>`.
- The public package gains `bin: { prime-agent: dist/bundle/cli.js, fleet-prime: dist/web/launcher.mjs }`, `piConfig { name: prime-agent, configDir: .prime/agent }`, Qredence repository/homepage/bugs metadata, and the root web-runtime trio (`react`, `react-dom`, `use-sync-external-store`) as pinned dependencies. `devDependencies`, `overrides`, and `private` are stripped; only `postinstall` survives from scripts.
- Outputs per run in `<out-dir>/artifacts/`: the four tarballs, `SHA256SUMS`, a channel pointer file (`stable` or `beta`) containing `v<version>`, and the manifest — `latest.json` for stable, `beta.json` for beta — carrying `version`, `package`, `tarball`, and the per-tarball sha256 list.
- Guards: refuses to wipe an out-dir outside `packages/coding-agent/release`; requires built `dist/` for all four packages and the packaged web runtime (`launcher.mjs` + `client`) before packing; `--version` defaults to `PRIME_AGENT_VERSION` env or the coding-agent package version.

## Binary builds

`scripts/build-binaries.sh` produces self-contained Bun executables locally ("Mirrors .github/workflows/build-binaries.yml" — upstream-side naming; this repo has no such workflow file):

```bash
./scripts/build-binaries.sh [--skip-deps] [--platform <name>]
```

Platforms: `darwin-arm64`, `darwin-x64`, `linux-x64`, `linux-arm64`, `windows-x64`. Flow: `npm ci` -> force-install cross-platform native bindings for all five targets (`@mariozechner/clipboard-*@0.3.0`, `@img/sharp-*`, `@img/sharp-libvips-*`) since `npm ci` only fetches the host platform's optionals -> `npm run build` -> per platform `bun build --compile --external koffi --target=bun-<platform> ./dist/bun/cli.js`. `koffi` stays external to avoid embedding ~74MB of `.node` binaries; Windows archives additionally carry `node_modules/koffi/.../win32_x64/koffi.node` beside the exe. Each archive also bundles `photon_rs_bg.wasm`, theme JSONs, interactive assets, `export-html`, `docs/`, `examples/`, `skills/`. Output lands in `packages/coding-agent/binaries/` as `pi-<platform>.tar.gz` (Unix, wrapped in a `pi/` directory for mise compatibility) and `pi-windows-x64.zip`, then gets extracted back for quick testing. These are the upstream-style `pi` binaries, separate from the npm/R2 distribution above.

## CI matrix

### GitHub Actions (`.github/workflows/ci.yml`)

On pushes to `main` and PRs against it, concurrency-canceled per ref:

- **`build-check`** ("Build and check"): pnpm 11.15.1 + Node 22 with npm cache and pnpm store cache keyed on `hashFiles('web/pnpm-lock.yaml')`, system libs as above, then `npm run build:ci` and `npm run check`.
- **`test`** matrix, each lane running from its package directory after `npm ci` + `npm run build:ci` (uv installed where needed): `agent-core`, `ai`, `tui` (`npm test`); `coding-agent 1/3` through `3/3` (`npm run test:ci -- --shard=N/3`); `coding-agent process smoke` (`test:process`); `coding-agent kernel` (`test:kernel`); `runtime python` (`prime-agent-runtime`: `uv run python -m unittest discover -s test`). All lanes 15-minute timeouts, `fail-fast: false`.
- **`test-web`**: installs both workspaces, `npm run build:ci`, then `npm run test:web`.
- **`build-check-test`**: aggregator job that fails unless all three needs report `success`.

`npm run build:ci` (`scripts/build-ci.mjs`) differs from plain `npm run build` only for `packages/ai`: CI type-checks with `tsgo -p tsconfig.build.json` instead of rebuilding, because the regular build regenerates `models.generated.ts` from live provider catalogs — not reproducible in CI.

### CircleCI (`.circleci/config.yml`)

Executor: Docker `cimg/node:22.23.2`. Commands pre-install system deps (same cairo/pango/rsvg set; `fd-find` gets a wrapper shim installed as `/usr/local/bin/fd` that emulates `fd`'s `--base-directory` flag over `fdfind`), pnpm 11.15.1 global, npm/pnpm caches keyed on lockfile checksums, and `uv` via pip when needed.

Workflow `ci` (skipped for scheduled triggers) mirrors and extends GHA: `build-check`; parameterized `test` jobs `test-agent-core`, `test-ai`, `test-tui`, `test-coding-agent-1-3`/`2-3`/`3-3` (large resource class, uv, junit output), `test-coding-agent-process`, `test-coding-agent-kernel`; `test-web` (junit XML for app and server); and a final `ci-success` gate requiring every listed job.

Workflow `nightly-process-stress` (scheduled triggers only) runs the `process-stress` job: `npm run build:ci`, uv, then `npm run test:process-stress` in `packages/coding-agent` with `PRIME_AGENT_STRESS_WORKERS: "10"`.

## Nightly and sync automation

- **`.github/workflows/nightly-process-stress.yml`** — cron `"0 9 * * *"` plus manual dispatch; single `process-stress` job, same shape as the CircleCI nightly.
- **`.github/workflows/upstream-sync.yml`** — cron `"17 4 * * *"`; job `Watch upstream releases` lists upstream tags via `git ls-remote --tags` against `UPSTREAM.repoUrl`, semver-sorts them, and compares the newest to `UPSTREAM.tag`. On a newer tag it creates branch `chore/upstream-sync-<tag>` (skipping silently if it already exists), runs `node scripts/sync-upstream.mjs --apply <tag>`, `npm install`, captures `--report <tag>`, commits `chore: sync vendored engine to upstream <tag>` touching `UPSTREAM`, `packages`, `prime-agent-runtime`, `package-lock.json`, pushes, and opens a PR whose body embeds the adapter-contract review checklist and the first 12KB of the report. A human merges it; the vendored engine changes only through this path or a maintainer running `--apply` by hand.
- **`.github/workflows/changelog-fragment.yml`** — guards the `.changes/` fragment flow used by `release.mjs`.

## Version pinning rules

- **`UPSTREAM` manifest pins the engine.** Currently `PrimeIntellect-ai/prime-agent` `v0.8.0`, sha `8d7deeab5861bf9d77bde3d8511046a5c799818d`, vendored paths `packages/{ai,agent,tui,coding-agent}` and `prime-agent-runtime`, with `packages/ai/src/models.generated.ts` whitelisted as build-regenerated. `sync-upstream.mjs --verify` re-resolves the tag, fails if the SHA drifts, diffs the vendored paths, and ignores only generated-path drift. This check runs first inside `npm run check` and blocks everything on mismatch.
- **Never publish the vendored scope locally.** Fleet releases tag this repo and ship tarballs to R2/GitHub Releases; `npm publish` of `@earendil-works/*` from here is forbidden (`AGENTS.md`, releasing section).
- **Two version lines coexist historically.** The fleet product cut independent tags (`v0.1.0`, `v0.2.0-origin`) alongside the upstream line in August 2026; today's release workflow consumes this repo's own `v*` tags. See [Lore](lore) for the cadence history (55 upstream tags in 99 days).
- **`scripts/release.mjs` is inherited tooling, not the fleet release path.** It bumps versions across workspaces, aggregates `packages/*/.changes/*.md` fragments into `CHANGELOG.md` files, commits, tags, and publishes to npm — i.e., the upstream-style publish flow. Fleet releases use the tag-triggered workflow instead; editing changelogs under `packages/` is prohibited anyway since they are vendored.
- **7-day dependency cooldown.** Root `.npmrc` sets `min-release-age=7`: version resolution never picks packages published less than seven days ago (locked versions and `npm ci` are unaffected; requires npm >= 11.10 to enforce). Dependabot's cooldown in `.github/dependabot.yml` matches. Urgent security fixes override explicitly: `npm install --min-release-age=0 <pkg>`.

## Related pages

- [Deployment overview](deployment) — surfaces and posture.
- [Installer](deployment--installer) — what happens on the user machine with the published artifacts.
- [Tooling](how-to-contribute--tooling) — the dev-time side of `npm run check`.
- [Design decisions](background--design-decisions) — rationale for verbatim vendoring.
