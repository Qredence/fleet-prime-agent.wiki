# Maintainers

**Active contributors:** Mario Zechner, kt, Zachary BENSALEM

## Role and expectations

Fleet is maintained as a product layer on top of a pinned upstream engine. Maintainers review and merge agent-authored PRs, keep the runtime pin current, own the release pipeline, and enforce the dependency and security policies documented in `AGENTS.md`, `docs/guides/releasing.md`, and `docs/guides/upstream-runtime.md`. Engine behavior (providers, models, daemon protocol, CLI) is developed in `PrimeIntellect-ai/prime-agent` — never patched inside this repository.

## Release runbook

Full detail in `docs/guides/releasing.md`; pipeline mechanics in [release pipeline](deployment--release-pipeline).

1. **Verify**: upgrade the `PRIME_AGENT_RUNTIME.json` pin if needed → `pnpm install` → `pnpm run check` (runtime manifest, biome, installer, rendering contracts, typechecks; does not run tests). Locally, release builds also set `PRIME_RUNTIME_VERIFY_TARBALL=1` to hash-verify the tarball.
2. **Build and pack**: `pnpm run build:web:release` (web build + `check:bundle` + bundle into `packages/fleet-prime/dist/web`) and `pnpm run release:pack`.
3. **Tag**: push a `v*` tag. The CircleCI `release` workflow does the rest — build, check, version stamp, pack (`qredence-fleet-<version>.tgz`), smoke test via `scripts/check-web-release.mjs` (isolated global install → boot → checks `/`, `/api/health`, `/api/workspace/tree`, one client asset → clean SIGTERM shutdown), then `npm publish` from CircleCI OIDC trusted publishing (`NPM_ID_TOKEN` exchanged with audience `npm:registry.npmjs.org`; npm upgraded to >= 11.5.1 in the job), `SHA256SUMS`, and the GitHub release via `scripts/publish-github-release.mjs`.
4. **Verify the release**: confirm the npm version and the GitHub release landed (the release script on `main` names releases with the bare tag, e.g. `v0.5.0`; the shipped `v0.5.0` release was retitled "Fleet Prime v0.5.0" by hand, and PR #101 updates the script to use that title automatically). The engine itself is never published by Fleet.

## Runtime upgrades

Follow `docs/guides/upstream-runtime.md`: update `PRIME_AGENT_RUNTIME.json` and the matching tarball URLs in `packages/fleet-prime/package.json` and `web/server/package.json`, run `pnpm install`, then `node scripts/check-prime-agent-runtime.mjs` (or `pnpm run check:runtime`), the web-server typechecks, and the daemon-runtime/bridge parity tests. Review changes to the runtime APIs consumed by `web/server` and the daemon protocol in the same PR; if the protocol or schema revision moved, review `web/docs/architecture/fleet-adapter-contract-v1.md`. Re-check the extract-zip advisory (see [dependencies](reference--dependencies)) against the new release before adopting it.

## npm package management

`@qredence/fleet` publishes exclusively through CircleCI trusted publishing — no `NPM_TOKEN` is stored anywhere; the job exchanges a job-scoped OIDC token for a short-lived `NPM_ID_TOKEN`. Recommended hardening once the trusted publisher works: on npmjs.com set Publishing access to "Require two-factor authentication and disallow tokens" so only the trusted publisher can publish, and add context expression restrictions such as `not job.ssh.enabled` (npm rejects OIDC tokens from SSH reruns). Provenance attestations are not supported from CircleCI — a documented trade-off.

## CI ownership

- **GitHub Actions**: `ci.yml` (build + check; web tests) on push/PR to `main`; `nightly-sanity.yml` daily; `changelog-fragment.yml` on PRs; Dependabot with a 7-day cooldown matching `minimumReleaseAge`.
- **CircleCI**: `ci` workflow (build-check, test-web, ci-success) on pushes/PRs; `release` workflow on `v*` tags, attached to the `github-release` context (a fine-grained `GITHUB_TOKEN` with Contents read/write on this repo only).

## Dependency policy enforcement points

`pnpm-workspace.yaml` (`minimumReleaseAge`, `trustPolicy`, `overrides`, `allowBuilds`) is the source of truth; Dependabot's cooldown must match it; `check:runtime` pins the engine; `check:bundle` enforces the eager-graph contract that constrains bundler-level dependencies; `pnpm run check` gates every PR.

## Handling security advisories

Advisories affecting Fleet's own tree are fixed by pin override (see the supply-chain table in [dependencies](reference--dependencies)) subject to the 7-day release-age rule, with the explicit `--config.minimum-release-age=0` escape hatch for urgent patches. Advisories reachable only through the pinned runtime are documented in `docs/guides/upstream-runtime.md` and reported upstream — there is nothing to override to.

## House workflow

Agents open PRs; humans merge. PR etiquette in `docs/guides/github-workflow.md`: label issues by affected surface, post exactly one final comment via `--body-file`, include `fixes #<number>`/`closes #<number>` in commit messages, work in feature branches, never merge a PR without explicit user approval. Parallel agents must follow the git rules in `AGENTS.md` — only stage files touched in the session, never `git add -A`.

## QA before release

Beyond `pnpm run check` and the web tests (`pnpm run test:web`, per-package vitest with deterministic server doubles), release candidates go through `scripts/check-web-release.mjs` (the CircleCI smoke step). Interactive verification uses the qa skills (`qa`, `qa-web-app`, `qa-tui`, `qa-cli`) and `pnpm run check:browser-smoke` / `check:web:release` where applicable; TUI-side testing guidance lives in `docs/guides/tmux-testing.md`.
