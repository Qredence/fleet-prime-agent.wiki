# Lore

The story of Fleet Prime Agent, told through verified commits. Every event below comes from git history, configuration files, or the guides.

## The engine came first

The repository opens on Aug 9, 2025 with "Initial monorepo setup with npm workspaces and dual TypeScript configuration" — but the bulk of its 4,672 commits carry the upstream Prime Agent engine's own development history, which the repo inherits. Mario Zechner, the engine's primary author, holds 3,063 of those commits. Fleet's own surface (the `web/` packages, the launcher, the scripts) is the recent layer on top of that foundation, and it always consumes the engine rather than containing it.

## The vendored-runtime era ends

For a while the web app shipped a vendored copy of the runtime. That ended on Aug 27, 2026 with commit b31d4d8a5, "feat(web): Replace vendored runtime with stock Prime Agent". From then on the engine is never vendored and never republished: `PRIME_AGENT_RUNTIME.json` pins it as a checksum-verified tarball (currently prime-agent 0.8.1, SHA-256 `46c24db1...77134475`) served from Qredence's R2 mirror. A related scar from the same week: commit b25143551 (Aug 25, 2026) reworked the installer so Fleet's `fleet-prime` shim ships "without clobbering user's prime-agent" — the launcher must coexist with any engine install the user already has.

## One lockfile to rule them all

The repo began as an npm-workspaces monorepo with separate TypeScript configurations. On Aug 31, 2026 (01:59 CET), PR #89 — "adopt Fluid surfaces, unify on pnpm, and recover unknown sessions" — moved everything onto a single pnpm workspace with one root `pnpm-lock.yaml`: 63 files changed, 1,921 insertions, 5,072 deletions. The same PR swept away the `.github/workflows/upstream-sync.yml` workflow (83 lines gone) and trimmed `ci.yml` and `nightly-sanity.yml`. The dependency-cooldown rule migrated too: the root `.npmrc`'s `min-release-age=7` became `minimumReleaseAge: 10080` (7 days expressed in minutes) in `pnpm-workspace.yaml`, mirrored by the Dependabot cooldown.

## The package gets a name

On Aug 31, 2026 (08:28 CET), PR #98 published the launcher to npm as `@qredence/fleet` — bins `fleet-agent` and `fleet-prime` — using GitHub Actions trusted publishing. Version 0.1.0 had to be bootstrapped manually with 2FA before the automated flow took over. The released package installs the pinned engine tarball as a dependency; Fleet never republishes Prime Agent itself.

## The bundle-contract incident

Hours later the same day (11:08 CET), PR #99 — a routine in-range dependency refresh — tripped the web client's bundle contract. The culprit was rolldown 1.2.5 (Vite 8's bundler): its new chunking merged the app shell into one eager chunk, growing the eager graph from 42 files / 352,192 bytes gzip to 18 files / 439 KB — a 24% jump that blew through `check:bundle`. The root cause was isolated builds re-chunking the client graph. The fix was to pin rolldown 1.2.4 in the `pnpm-workspace.yaml` overrides "until upstream chunking settles". The incident is why the bundle ratchet is enforced as a hard contract in `web/app/scripts/check-bundle-budget.mjs`.

## The pipeline moves to CircleCI

PR #100 (Aug 31, 2026, 12:44 CET) moved publishing from GitHub Actions to CircleCI, deleting the 187-line `.github/workflows/release-fleet.yml` and adding the 176-line `scripts/publish-github-release.mjs`. A `v*` tag now triggers the CircleCI `release` workflow: build, checks with tarball verification, version stamp, pack, smoke test, then npm publish via CircleCI OIDC trusted publishing (`NPM_ID_TOKEN`, no stored npm tokens) plus a GitHub release with SHA256SUMS. The trade-off is documented: provenance attestations are not supported from CircleCI, so releases publish without them. v0.5.0, tagged the same day, was the first release through the new pipeline; its GitHub release was retitled "Fleet Prime v0.5.0" by hand, and PR #101 (open at the time of writing) updates `publish-github-release.mjs` to title future releases "Fleet Prime v<version>" — on `main` as of this snapshot the script still names releases with the bare tag.

## Hardening the supply chain

The overrides in `pnpm-workspace.yaml` read like an incident log: `cytoscape: 3.34.0` kept because 3.34.1 published without provenance (a trust downgrade); `shiki: 4.4.2` to unify highlighter types between streamdown and @pierre/diffs; `nanoid: ^3.3.18` for GHSA-2v37-7h3g-55p8; security pins for `rimraf` and `shell-quote`; and the rolldown pin from the bundle incident. The `trustPolicy: no-downgrade` rule carries documented exclusions for lockfile entries published without provenance (`@pierre/theme@2.0.0`, the npm re-published semver 5.7.2/6.3.1, `undici-types@6.21.0`). One advisory is known and unfixable from Fleet: GHSA-jmr9-qjv8-65gv (extract-zip <= 2.0.1 symlink path traversal, no patched release — the latest extract-zip release remains 2.0.1, from 2020), reachable through the pinned runtime's dependency tree and documented in `docs/guides/upstream-runtime.md` with instructions to recheck on every runtime bump. As part of the same cleanup, 50 stale local-only upstream tags were pruned on Aug 31, 2026.

## One morning, five pull requests

The whole modernization compressed into a single day: PR #89 at 01:59, PR #97 at 04:09, PR #98 at 08:28, PR #99 at 11:08, and PR #100 at 12:44 — all on Aug 31, 2026. The version tags record the push too: all five `v*` tags point into the 2026 line, and v0.1.0's target commit (Aug 15, 2026) is dated after v0.2.0's (Jun 23, 2026) — consistent with tags being laid down as the release machinery was rebuilt rather than carved at each version's development time.
