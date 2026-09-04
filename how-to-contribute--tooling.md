# Toolchain

Active contributors: Zachary BENSALEM, Mario Zechner, kt

Fleet is a single pnpm 11 workspace. The root `package.json` pins
`pnpm@11.15.1` and requires Node.js `>=22.12.0`. The five workspace members
are `web/app`, `web/design`, `web/protocol`, `web/server`, and
`packages/fleet-web`.

## Workspace commands

```bash
pnpm install
pnpm run check
pnpm run test:web
pnpm run build:web:release
```

Use pnpm at the repository root. Do not run `npm install` or `npm ci` there;
the repository uses the single `pnpm-lock.yaml`.

## Quality gate

`scripts/check.mjs` runs the runtime manifest check first, then Biome, then
the independent boundary, installer, rendering, and workspace typecheck
stages. `pnpm run check` is read-only; pass `--write` to the underlying check
script only when intentionally formatting files.

The web typecheck scripts use `tsgo --noEmit`. `web/design` also runs
OpenUI, message identity, agent-plan, component, registry, and rendering
checks through `scripts/render-checks.mjs`.

## Build and package tooling

- `web/app` builds with Vite and checks the welcome-route chunk graph.
- `scripts/build-web-release.mjs` copies the client output and bundles the
  server entry with esbuild into `packages/fleet-web/dist/web`.
- `scripts/check-package.mjs` validates the package manifest, npm dry-run,
  tarball allowlist, and packed-web smoke test.
- `scripts/check-web-release.mjs` installs a tarball in a temporary prefix,
  boots the launcher, probes the HTTP surface, and checks clean shutdown.

## Test tooling

`web/app` and `web/server` use Vitest. The app uses happy-dom and Testing
Library; server tests use deterministic connection doubles. Playwright smoke
tests live in `web/app/playwright/` and use the config in
`web/app/playwright.config.ts`. The root `pnpm run test:web` runs package test
scripts recursively.

Manual terminal testing follows `docs/guides/tmux-testing.md`. The optional
React Doctor audit follows `docs/guides/react-doctor.md` and reads
`web/doctor.config.jsonc`.

## Dependency policy

`pnpm-workspace.yaml` sets a seven-day release age, no-downgrade trust policy,
restricted install scripts, and explicit overrides. `.github/dependabot.yml`
uses a matching seven-day cooldown. Do not bypass the policy for routine
updates.

## CI and release scripts

CircleCI is defined in `.circleci/config.yml`. It runs build/check, web tests,
Linux package verification, macOS package verification, Changeset release
preparation, and guarded publication. The only checked-in GitHub Actions
workflow is `.github/workflows/changelog-fragment.yml`.

Important scripts include:

| Script | Purpose |
| --- | --- |
| `scripts/check.mjs` | Repository quality-gate orchestrator |
| `scripts/check-prime-agent-runtime.mjs` | Runtime pin and checksum checks |
| `scripts/check-web-boundaries.mjs` | Browser/runtime import boundary |
| `scripts/check-source-installer.mjs` | Installer static and smoke checks |
| `scripts/build-web-release.mjs` | Packaged client/server assembly |
| `scripts/check-package.mjs` | npm package verification |
| `scripts/check-web-release.mjs` | Packed web runtime smoke test |
| `scripts/prepare-release.mjs` | Changesets release pull request |
| `scripts/publish-release.mjs` | npm and GitHub publication |

See [debugging](how-to-contribute--debugging) for failures and
[the release pipeline](deployment--release-pipeline) for publication.
