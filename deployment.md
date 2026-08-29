# Deployment

Active contributors: Zachary BENSALEM, Sebastian Müller, Seth Karten, kt

Fleet Prime Agent is a local install, not a hosted service. The web UI,
adapter server, and pinned Prime Agent runtime all run on the user's machine;
the production host binds to loopback only. There is no server fleet, no
multi-user deployment, and no remote state. Two delivery paths exist:

1. **Source install** (`install.sh` via `fleet-prime.sh install`) — clone,
   install dependencies, build the production web bundle, link a launcher shim.
   This is the recommended path for users.
2. **Packed release** (`npm pack ./packages/fleet-prime`) — produced by the
   tag-triggered release pipeline; see [Release pipeline](deployment--release-pipeline).

The launcher package itself is documented in
[packages/fleet-prime](packages--fleet-prime); first-run steps are in
[Getting started](overview--getting-started).

## Source installer

`install.sh` is POSIX sh. `fleet-prime.sh install` is a thin wrapper that
re-executes it. The installer:

1. Requires `git`, `node` (>= 22.8.0, checked with an inline version test),
   and `npm`.
2. Prepares the checkout in the current directory: reuses a directory that is
   already a `Qredence/fleet-prime-agent` clone (matched by normalized
   `remote.origin.url`, https or ssh), clones into an empty directory, and
   refuses anything else with "refusing to overwrite".
3. Selects pnpm: uses a system pnpm 11 if present, otherwise falls back to an
   ephemeral `npm exec --yes --package=pnpm@<version>` invocation.
4. Builds: `npm ci --no-audit --no-fund`, `pnpm install --dir web
   --frozen-lockfile`, `npm run build` (which is `build:web:release`), then
   `pnpm --dir web --filter @prime-agent/web build` and `node
   scripts/build-web-release.mjs` again. The second pair duplicates what
   `npm run build` already did; it is harmless but redundant.
5. Installs the `fleet-agent` shim.

### Environment overrides

| Variable | Default | Purpose |
| --- | --- | --- |
| `PRIME_AGENT_REPOSITORY_URL` | `https://github.com/Qredence/fleet-prime-agent.git` | Repository to clone (also used for the matching-checkout test) |
| `PRIME_AGENT_REPOSITORY_REF` | `main` | Branch or tag to clone, single-branch |
| `PRIME_AGENT_PNPM_VERSION` | `11.15.1` | Ephemeral pnpm version when no system pnpm 11 exists |
| `PRIME_AGENT_SHIM_DIR` | `~/.local/bin` | Directory for the `fleet-agent` shim; falls back to a per-user tmpdir if `$HOME` is not writable |

### Shim and coexistence with prime-agent

The shim is a three-line `#!/bin/sh` wrapper that execs
`<checkout>/fleet-prime.sh "$@"`, stamped with the install date and checkout
path. It is written to `$PRIME_AGENT_SHIM_DIR` or `~/.local/bin` (XDG-friendly,
no sudo). If the shim dir is not on `PATH`, the installer prints instructions
instead of claiming success.

Coexistence with the upstream `prime-agent` binary is explicit: the installer
detects an existing `prime-agent` on `PATH`, prints where it is, and never
touches it. Fleet installs only under the names `fleet-agent` / `fleet-prime`.
Both products share the `~/.prime/agent/` state directory (see below).

### Installer gates

`scripts/check-source-installer.mjs` has two modes:

- `--static` (runs inside `npm run check` as `check:installer`): validates
  shell syntax with `sh -n`, asserts required markers are present
  (`git clone`, `npm ci`, `--frozen-lockfile`, `npm run build`,
  `scripts/build-web-release.mjs`, `install_fleet_agent_shim`,
  `fleet-prime.sh`, the repository URL), and asserts release-only leftovers
  are absent (`PRIME_AGENT_DOWNLOAD_BASE_URL`, `R2_PUBLIC_BASE_URL`,
  `install-beta.sh`, `npm install -g --no-fund`, `npm link`).
- `--smoke` (`npm run test:source-installer`): mirrors the working tree into a
  temp git repo, runs the installer against it end to end, then boots the
  installed web runtime and probes `/`, `/api/health`, `/api/workspace/tree`,
  and one client asset. It also asserts the reuse path ("Using existing
  … checkout" without re-cloning), asserts a sentinel user-installed
  `prime-agent` in a fake npm prefix survives byte-identical, and asserts a
  non-empty unrelated directory is refused.

`scripts/install-shim-test.sh` is a smaller standalone shim smoke test with
the same no-clobber assertion.

## Runtime pin and distribution

The engine is consumed as a stock, checksum-pinned tarball. The pin lives in
`PRIME_AGENT_RUNTIME.json` at the repo root:

```json
{
  "package": "prime-agent",
  "version": "0.8.1",
  "tarball": "https://pub-728493de92a943e2a9b2d17b4719f318.r2.dev/releases/v0.8.1/prime-agent-0.8.1.tgz",
  "sha256": "46c24db1782dd31adc35d5c6cbcc75564faba6ced3bf2ccf03d836ee77134475"
}
```

The tarball URL points at a Qredence Cloudflare R2 public bucket that mirrors
the stock upstream release (`PrimeIntellect-ai/prime-agent` publishes no npm
package; R2 tarballs are its distribution channel). `packages/fleet-prime`
depends on three pinned tarballs from the same release directory:
`prime-agent`, `@earendil-works/pi-agent-core`, and `@earendil-works/pi-ai`.

`scripts/check-prime-agent-runtime.mjs` (runs first inside `npm run check` as
`check:runtime`) cross-checks the manifest against four dependency
declarations and fails on any drift:

| Check | Source |
| --- | --- |
| Manifest shape | package name `prime-agent`, semver version, tarball path ends with `prime-agent-<version>.tgz`, lowercase 64-hex sha256 |
| Launcher dependency | `packages/fleet-prime/package.json` `dependencies["prime-agent"]` equals the manifest tarball URL |
| Adapter dependency | `web/server/package.json` `dependencies["prime-agent"]` equals the manifest tarball URL |
| Root lockfile | `package-lock.json` entry `node_modules/prime-agent` has the manifest version and resolved URL |
| Web lockfile | `web/pnpm-lock.yaml` contains both `specifier: <tarball>` and `prime-agent@<tarball>` |
| Tarball hash (opt-in) | with `PRIME_RUNTIME_VERIFY_TARBALL=1` (set in the release workflow), downloads the tarball and verifies SHA-256 against the manifest and SHA-512 integrity against the lockfile |

## Where state lives

All persistent state is on the local filesystem. The runtime's
`getAgentDir()` resolves to `~/.prime/agent/` (overridable via
`PI_CODING_AGENT_DIR` / `PRIME_AGENT_CODING_AGENT_DIR`):

| State | Location |
| --- | --- |
| Session transcripts | `~/.prime/agent/sessions/<sessionId>.jsonl` (flat root; legacy per-cwd `--cwd--` dirs are migrated on startup) |
| Session presentation sidecar | `~/.prime/agent/session-artifacts/<sessionId>/presentation.json` (written by `web/server/src/prime-agent-presentation.ts`) |
| Plan presentation sidecar | `~/.prime/agent/session-plan-presentations/` |
| Managed attachments | `~/.prime/agent/session-attachments/<sessionId>/` (25 MiB per file, 100 MiB per turn caps) |
| Provider credentials | `~/.prime/agent/auth.json` (`AuthStorage`) |
| Model registry / custom providers | `~/.prime/agent/models.json` |
| Settings | `~/.prime/agent/settings.json` (`SettingsManager`, cwd-scoped) |
| Fleet project registry | `~/.prime/agent/fleet-projects.json` (`ProjectRegistry`) |
| IPython kernel venv | `~/.prime/agent/kernel-venv/` (fallback under XDG data home) |
| Daemon and client logs | `~/.prime/agent/logs/` (one JSON-lines log per daemon socket) |
| Daemon socket | `$TMPDIR/prime-agent-<uid>/daemon.sock` via `defaultDaemonSocketPath()` (e.g. `/var/folders/…/T/prime-agent-501/daemon.sock` on macOS) |

The session directory itself can be redirected with `PRIME_AGENT_SESSION_DIR`
or `PRIME_AGENT_CODING_AGENT_SESSION_DIR`, or a per-cwd `sessionDir` setting;
`web/server/src/daemon-runtime.ts` (`sessionDirectoryForCwd`) resolves the
same effective store the CLI uses. The launcher sets
`PRIME_AGENT_WORKSPACE_ROOT` to the invocation cwd so the server knows which
directory is the user's workspace.

## Upgrade

- **Fleet itself (source install):** re-run `./fleet-prime.sh install` inside
  the checkout. The installer reuses the existing checkout, re-runs the
  dependency installs, and rebuilds the web bundle; or manually `git pull`,
  `npm ci`, `pnpm install --dir web`, `npm run build:web:release`.
- **Runtime pin:** update `PRIME_AGENT_RUNTIME.json` and the matching tarball
  URLs in `packages/fleet-prime/package.json` and `web/server/package.json`,
  run `npm install` plus `pnpm --dir web install`, then
  `node scripts/check-prime-agent-runtime.mjs`, the web typechecks, and the
  adapter parity tests (`web/server/src/__tests__/daemon-runtime.test.ts`,
  `prime-bridge.test.ts`, `event-mapper.test.ts`, `fleet-contract.test.ts`).
  Engine behavior changes are upstreamed, never patched in this repo.

## Rollback

Pinned releases stay downloadable at versioned R2 URLs
(`releases/v<version>/prime-agent-<version>.tgz`), so rolling back a runtime
upgrade is reverting the pin commit and reinstalling; the previous tarball
does not disappear. The release workflow keeps prior GitHub releases and
their `SHA256SUMS` artifacts for the packed Fleet launcher as well.

## Related

- [Release pipeline](deployment--release-pipeline) — tag-triggered build, pack, smoke, publish
- [packages/fleet-prime](packages--fleet-prime) — launcher package
- [Getting started](overview--getting-started) — install and first run
- [Security](security) — loopback-only host and trust boundaries
- [How to monitor](how-to-monitor) — health endpoint and state locations
