# Deployment

How Fleet Prime Agent reaches users. This is a local-first product: there is no hosted backend to deploy. "Deploying" means building the release artifacts in CI, publishing them to the Qredence R2 bucket and GitHub Releases, and having each user install and run the result on their own machine, where it binds to loopback only.

## What deployment means here

The product is two things in one repository:

- A **vendored engine** (`packages/ai`, `packages/agent`, `packages/tui`, `packages/coding-agent`, `prime-agent-runtime`) copied byte-for-byte from the upstream release pinned in `UPSTREAM`.
- A **fleet web product** (`web/app`, `web/design`, `web/protocol`, `web/server`) plus fleet-owned glue (`scripts/`, `install.sh`, `fleet-prime.sh`, workflows).

Deployment therefore has three surfaces:

| Surface | Where it runs | What happens |
| --- | --- | --- |
| User machine | macOS/Linux/Windows dev boxes | `install.sh` clones or reuses the checkout, builds, and links the `fleet-prime` and `prime-agent` commands. `fleet-prime` serves the web interface on `127.0.0.1:3000` (see [Installer](deployment--installer)). |
| CI | GitHub Actions and CircleCI | Every push to `main` and every PR builds and tests. Tag pushes (`v*`) run the release pipeline (see [Release pipeline](deployment--release-pipeline)). |
| Release channel | Qredence R2 bucket + GitHub Releases | Tarballs, checksums, channel manifests (`latest.json`, `beta.json`), and rendered installers under a public base URL. |

## Runtime posture

Per `SECURITY.md`: the product executes model-generated Python and project commands with the user's own permissions; worker and kernel processes improve lifecycle isolation but are not a security sandbox. Accordingly the shipped web launcher (`scripts/prime-agent-web-launcher.mjs`) accepts loopback hosts only (`127.0.0.1`, `localhost`, `::1`), rejects requests whose `Host`/`Origin` headers are not loopback, and there are no auth tokens: single user, single machine, nothing exposed beyond localhost. Do not front it with an open proxy expecting multi-user safety.

## Page map

- [Installer](deployment--installer) — `install.sh` flow, `fleet-prime.sh` argument handling and symlink resolution, global linking, troubleshooting.
- [Release pipeline](deployment--release-pipeline) — `.github/workflows/release-prime-agent.yml` jobs, artifact packing, web release assembly, CI matrix across GitHub Actions and CircleCI, nightly automation, version pinning rules.
- [Getting started](overview--getting-started) — user-facing quickstart (prerequisites, install, run).
- [Design decisions](background--design-decisions) — why the engine is vendored verbatim rather than forked.
- [Tooling](how-to-contribute--tooling) — dev-time check pipeline behind `npm run check`.
- [Lore](lore) — release cadence history, including the 55-tags-in-99-days stretch.

## Key source files

| File | Purpose |
| --- | --- |
| `install.sh` | Source installer: checkout, dependencies, build, global CLI link |
| `fleet-prime.sh` | User launcher: `install` subcommand and web server startup |
| `SECURITY.md` | Supported versions, reporting, threat posture |
| `UPSTREAM` | Pins the vendored engine tag and SHA |
