# Release pipeline

**Active contributors:** Zachary BENSALEM

CircleCI is the release system for `@qredence/fleet`. The pipeline validates
the web workspace, builds and packages the launcher, installs the exact
artifact on Linux and macOS, then publishes the immutable npm version and a
GitHub release. Release versioning is driven by Changesets and merged release
commits on `main`, not by a tag-triggered CircleCI workflow.

## Pipeline overview

```mermaid
graph LR
    A["Change lands on main"] --> B["CircleCI ci workflow"]
    B --> C["build-check + test-web"]
    C --> D["package-verify-linux"]
    D --> E["package-verify-macos"]
    E --> F["ci-success"]
    F --> G["release-prepare<br/>pending Changesets"]
    F --> H["release-publish<br/>version commit"]
    G --> I["Release PR"]
    I --> A
    H --> J["npm + GitHub release"]
```

The workflow definition is in `.circleci/config.yml`. Its release jobs are
filtered to branch `main` and ignore tags. `release-prepare` is a no-op when
there are no pending Changesets. `release-publish` is a no-op unless the
current commit is a generated version commit for `@qredence/fleet`.

## Validation jobs

The `build-check` job runs in `cimg/node:22.23.2`:

1. installs native libraries needed by the design package;
2. installs pnpm 11.15.1 and the root lockfile;
3. runs `pnpm run build:web:release`;
4. runs `pnpm run check`;
5. fetches `origin/main` and runs `pnpm run check:changeset`;
6. runs the release automation tests with `pnpm run test:release`;
7. persists `packages/fleet-web/dist` for downstream jobs.

The `test-web` job rebuilds the web bundle and runs Vitest for
`@prime-agent/web` and `@prime-agent/web-server`, storing JUnit results.

`package-verify-linux` uses Node 22.12.0, verifies the pinned runtime with
`PRIME_RUNTIME_VERIFY_TARBALL=1`, and runs
`node scripts/check-package.mjs --out-dir dist-release`. That script checks
the manifest, runs an npm pack dry run, validates the tarball allowlist, and
invokes the packed-web smoke test. The tarball is persisted for the macOS
job and the release publisher.

`package-verify-macos` installs Node 22.12.0, installs the exact Linux-produced
tarball in a temporary global npm prefix, and runs
`node scripts/check-web-release.mjs --package ...`. The smoke test starts the
launcher on an ephemeral loopback port and checks `/`,
`/api/health`, `/api/workspace/tree`, a client JavaScript asset, and clean
SIGTERM shutdown.

## Release preparation

After `ci-success`, `release-prepare` runs on `main` with the
`release-automation` CircleCI context:

1. `scripts/prepare-release.mjs --print-version` reads the Changesets status
   and computes the next stable version for `@qredence/fleet`.
2. `pnpm run release:prepare` verifies the branch, release plan, and
   `FLEET_RELEASE_VERSION`.
3. The script uses the GitHub API to create `release/fleet-v<version>`,
   generate the Changesets version commit, push the branch, and open the
   release pull request.

The release script refuses to overwrite an unmanaged release branch or modify
files outside the package manifest, package changelog, and deleted Changeset
files. Maintainers review and merge the generated pull request.

## Publication

The merged version commit reaches `release-publish` with the
`github-release` context. The job attaches the verified `dist-release`
workspace, installs npm 11.15.0, and runs `pnpm run release:publish`.

`scripts/publish-release.mjs`:

- validates `@qredence/fleet` and the npm registry in the package manifest;
- recognizes only a main-branch version commit containing the package
  manifest, changelog, and Changesets output;
- skips historical versions at or below its public baseline;
- computes the local tarball SHA-256;
- obtains a short-lived CircleCI OIDC token with audience
  `npm:registry.npmjs.org` and runs `npm publish --access public`;
- waits for the version to appear in npm and compares the remote tarball
  checksum with the verified local artifact;
- writes `dist-release/SHA256SUMS`;
- invokes `scripts/publish-github-release.mjs`.

If npm already contains the same version, publication resumes only when the
remote tarball checksum matches. A different checksum is rejected because npm
versions are immutable. The `release_retry` CircleCI parameter sets
`FORCE_RELEASE=1` for an explicitly requested retry.

## GitHub release assets

`scripts/publish-github-release.mjs` requires `GITHUB_TOKEN`,
`RELEASE_VERSION`, and `CIRCLE_SHA1`. It derives the repository from the
canonical release configuration, verifies that tag `v<version>` points to the
CircleCI commit, creates or reuses the GitHub release named
`Fleet Prime v<version>`, and uploads:

- `qredence-fleet-<version>.tgz`;
- `SHA256SUMS`.

Re-running the job replaces same-named assets rather than creating duplicate
files. The GitHub release notes state that npm uses CircleCI trusted
publishing without provenance attestations and instruct users to verify the
checksum.

## Required credentials and setup

The `release-automation` context holds the narrowly scoped GitHub credential
used to create release pull requests. The `github-release` context holds the
GitHub Contents credential used to create the release and upload its two
assets. npm publishing uses CircleCI OIDC rather than a stored `NPM_TOKEN`.

Configure npm Trusted Publishing with the CircleCI organization, project,
pipeline definition, and repository values recorded in `.circleci/info.yml`
and CircleCI project settings. The operational checklist is
`docs/guides/releasing.md`; it also documents context restrictions and the
known no-provenance limitation.

## Failure handling

Do not republish a version after npm accepted it. If publication failed after
npm succeeded, verify the remote checksum and rerun the GitHub-release portion
through the guarded pipeline. If the artifact is wrong, publish a new patch
version. Published npm versions cannot be reused.

The package contents and launcher entry points are described in
[Fleet launcher](packages--fleet-web).