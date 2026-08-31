# Release pipeline

**Active contributors:** Zachary BENSALEM

Fleet releases run on CircleCI. Pushing a `v*` tag builds, checks, smoke-tests, publishes `@qredence/fleet` to npm via OIDC trusted publishing, and creates the GitHub release with the tarball and `SHA256SUMS`. The GitHub Actions release workflow was removed in PR #100 (2026-08-31); CircleCI is the single release system. The as-built source of truth is `.circleci/config.yml` plus `scripts/publish-github-release.mjs` and `scripts/check-web-release.mjs`; the operator-facing checklist is `docs/guides/releasing.md`.

## Pipeline overview

```mermaid
graph LR
    A["git tag v0.5.0 &amp; push"] --> B["CircleCI release workflow<br/>(context: github-release)"]
    B --> C["checkout + system deps + pnpm 11.15.1<br/>+ pnpm install --frozen-lockfile"]
    C --> D["Resolve release version<br/>CIRCLE_TAG#v → semver check → $RELEASE_VERSION"]
    D --> E["pnpm run build<br/>(web build + check:bundle + bundle into dist/web)"]
    E --> F["pnpm run check<br/>PRIME_RUNTIME_VERIFY_TARBALL=1"]
    F --> G["Stamp version from tag<br/>pnpm --dir packages/fleet-prime version"]
    G --> H["Pack → dist-release/qredence-fleet-&lt;v&gt;.tgz"]
    H --> I["Smoke test packed artifact<br/>scripts/check-web-release.mjs"]
    I --> J["Upgrade npm to latest<br/>(needs >= 11.5.1)"]
    J --> K["npm publish --access public<br/>NPM_ID_TOKEN from CircleCI OIDC"]
    K --> L["SHA256SUMS over tarball"]
    L --> M["scripts/publish-github-release.mjs<br/>GitHub release + assets"]
```

## Step by step

Every step below is one `run` block in the `release` job of `.circleci/config.yml`, in order. The executor is `cimg/node:22.23.2`; the job attaches the `github-release` CircleCI context and only fires for tags matching `/^v[0-9].*/` (branch filters ignore everything).

1. **Checkout, system dependencies, pnpm, install.** Installs the cairo/pango/rsvg native deps the design stack needs, `fd-find` + `ripgrep` (with the `fdfind` → `fd` symlink), pins pnpm 11.15.1, restores the lockfile-keyed pnpm cache, and runs `pnpm install --frozen-lockfile` from the single root lockfile.
2. **Resolve release version.** Strips the leading `v` from `CIRCLE_TAG`, validates it against semver (`^[0-9]+\.[0-9]+\.[0-9]+([.-][0-9A-Za-z.-]+)?$`, so `0.5.0-beta.1` is fine), exports `RELEASE_VERSION` through `$BASH_ENV`, and fails the job on a malformed tag.
3. **Build web release bundle.** `pnpm run build` = `build:web:release`: builds `@prime-agent/web`, enforces the eager-graph bundle contract (`check:bundle`), then `scripts/build-web-release.mjs` copies the client build and esbuild-bundles the server into `packages/fleet-prime/dist/web/` (externals match the package's pinned dependencies, so the engine tarball stays external).
4. **Run checks with runtime tarball verification.** `pnpm run check` with `PRIME_RUNTIME_VERIFY_TARBALL=1`. This is the full validation suite, and the runtime check goes beyond the usual manifest cross-check: `scripts/check-prime-agent-runtime.mjs` downloads the pinned tarball from the R2 mirror, verifies its SHA-256 against `PRIME_AGENT_RUNTIME.json` **and** its SHA-512 against the `pnpm-lock.yaml` integrity entry. A release never publishes against an engine tarball whose bytes have not been verified this exact run.
5. **Stamp fleet package version.** `pnpm --dir packages/fleet-prime version ${RELEASE_VERSION} --no-git-tag-version --allow-same-version`. The committed `package.json` carries a placeholder version (currently `0.1.0`); the release version exists only inside this job, taken from the tag. The git tree never carries release versions, and a rebuilt tag reproduces the same stamp.
6. **Pack release artifact.** `pnpm pack` into `dist-release/`, asserting `dist-release/qredence-fleet-${RELEASE_VERSION}.tgz` exists.
7. **Smoke test packed artifact.** `node scripts/check-web-release.mjs --package dist-release/…tgz`. The smoke test installs the exact packed tarball into a temporary global npm prefix, verifies both bins plus `dist/web/launcher.mjs` and `dist/web/server/server.js` landed, boots the launcher from an empty workspace (`--host 127.0.0.1 --port 0`), parses the printed URL, and checks: `GET /` is 200, `GET /api/health` returns `ok: true`, `GET /api/workspace/tree` reports the workspace root, and one client JS asset is served. It then sends `SIGTERM` and requires a clean shutdown (exit code 143 accepted) and greps the output for missing-module errors. This is the last gate before publish.
8. **Upgrade npm for trusted publishing.** `sudo npm install --global npm@latest` — trusted publishing needs npm >= 11.5.1 on Node 22.14+.
9. **Publish to npm.** From `packages/fleet-prime`: `export NPM_ID_TOKEN=$(circleci run oidc get --claims '{"aud": "npm:registry.npmjs.org"}')` then `npm publish --access public`. No npm token is stored anywhere — the job exchanges its short-lived CircleCI OIDC token (audience `npm:registry.npmjs.org`) for a publish token at publish time.
10. **Generate checksum.** `sha256sum` of the tarball into `dist-release/SHA256SUMS` (printed to the log).
11. **Publish GitHub release.** `node scripts/publish-github-release.mjs` (see below).

Finally `dist-release/` is stored as CircleCI artifacts.

## GitHub release script

`scripts/publish-github-release.mjs` requires `GITHUB_TOKEN`, `RELEASE_VERSION`, and `CIRCLE_SHA1`. It derives owner/repo from `packages/fleet-prime/package.json` `repository.url` (not from `CIRCLE_PROJECT_USERNAME`/`REPONAME`, which are unreliable for app-connected projects — a fix that landed inside PR #100). It:

- finds the release for tag `v<version>` or creates it, targeting the tagged commit (`CIRCLE_SHA1`), marking prereleases when the version contains `-`
- the release **name is the bare tag** (`v0.5.0`); the body is generated notes that start with "Fleet Prime release `<version>`", list the two artifacts, state that npm publishing used trusted publishing **without provenance attestations**, and instruct verifiers to check the SHA-256 before installing
- uploads `qredence-fleet-<version>.tgz` and `SHA256SUMS` as assets, deleting any same-named asset first, so a re-run of the job replaces the assets instead of failing on a conflict

## Required one-time setup

From `docs/guides/releasing.md`:

1. **CircleCI context `github-release`** holding `GITHUB_TOKEN`: a fine-grained GitHub PAT with Contents read/write on `Qredence/fleet-prime-agent` only. The release job attaches this context; it is the only stored credential in the pipeline.
2. **npm trusted publisher.** On npmjs.com under `@qredence/fleet` → Trusted Publishing, add a **CircleCI** publisher with the organization ID and project ID from `.circleci/info.yml`, the pipeline definition ID from CircleCI Project Settings, and VCS origin `github.com/Qredence/fleet-prime-agent`, allowing `npm publish`. Optionally bind it to the `github-release` context ID as well.

Recommended hardening: after trusted publishing works, set the package to "Require two-factor authentication and disallow tokens" on npm, and consider a CircleCI context expression such as `not job.ssh.enabled` (npm rejects OIDC tokens from SSH reruns).

## The 0.1.0 bootstrap story

npm's trusted-publisher settings require the package to already exist, so the first version cannot use trusted publishing. `@qredence/fleet@0.1.0` was therefore published once, manually, with 2FA (`pnpm run build:web:release && npm publish ./packages/fleet-prime --access public` after `npm login`). Every tagged release after that (v0.5.0 was the first CircleCI-published release, 2026-08-31) flows through this pipeline with no stored npm token. The bootstrap will not repeat for `@qredence/fleet`.

## The no-provenance trade-off

npm provenance attestations are not supported for CircleCI trusted publishing yet, so Fleet releases publish **without** them (stated in the release notes and in `docs/guides/releasing.md`). Compensating controls: the OIDC publish is bound to the specific CircleCI org/project/pipeline-definition, the tarball is smoke-tested before publish, and `SHA256SUMS` is attached to the GitHub release for verifiers. If npm adds CircleCI provenance support, revisit — until then the trade-off is documented, not hidden.

## Day-2 operations

- **Re-running a failed release job.** "Rerun job from start" in CircleCI. Everything is idempotent up to publish: the version stamp uses `--allow-same-version`, the pack overwrites, and the smoke test is stateless. If the failure happened after `npm publish` succeeded, do **not** re-publish the same version (npm forbids it); re-run only the GitHub-release step by rerunning the job — `publish-github-release.mjs` reuses the existing release and replaces same-named assets, so the second run repairs the release page instead of duplicating anything.
- **Deleting a bad tag/release.** Delete the GitHub release, delete the git tag, fix, re-tag. A published npm version can never be reused: if the version already reached npm, ship a new version (patch bump) instead — npm republishing is impossible and that is deliberate.
- **Scheduled-run hygiene.** The `ci` workflow is gated with `when: not equal [schedule, << pipeline.trigger.type >>]`, so scheduled pipeline runs do not trigger the CI jobs; only the `release` workflow reacts to tags.

## What CI (non-release) runs

Both CI systems run the same shape, so a PR is checked twice by design:

| | GitHub Actions | CircleCI |
| --- | --- | --- |
| Trigger | push/PR to `main` | pushes/PRs (tags ignored; scheduled triggers excluded) |
| Build + check job | `build-check`: `pnpm run build` then `pnpm run check` | `build-check`: identical |
| Test job | `test-web`: `pnpm run test:web` | `test-web`: per-package vitest with JUnit output, stored as test results and artifacts |
| Gate | `build-check-test` (verifies both) | `ci-success` (requires both) |
| Extras | `nightly-sanity.yml` (daily 09:00 UTC, build + check + tests), `changelog-fragment.yml` (PR fragment check) | — |

Releases are CircleCI-only because that is where the trusted-publisher binding (org/project/pipeline-definition IDs) lives; duplicating publishes on GitHub Actions would need a second trusted publisher and a second set of OIDC bindings, and the GitHub Actions release workflow was deleted in PR #100 to keep exactly one publish path.
