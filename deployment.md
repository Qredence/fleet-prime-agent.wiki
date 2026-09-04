# Deployment

**Active contributors:** Zachary BENSALEM, Mario Zechner

Fleet is distributed as a local application. Deployment means building and
publishing the `@qredence/fleet` npm package, not operating a hosted service.
The package contains the Fleet web bundle and launcher, while Prime Agent is
installed as a separate checksum-pinned runtime dependency.

## What gets deployed

The public package is defined by `packages/fleet-web/package.json`. Its
allowlist contains:

- `bin/fleet-prime.mjs`, exposed as both `fleet-agent` and `fleet-prime`;
- `dist/web/client/`, the browser bundle;
- `dist/web/server/`, the bundled Fleet server handlers;
- `dist/web/launcher.mjs`, the Node HTTP launcher;
- `README.md`, `CHANGELOG.md`, and `LICENSE`.

The release build is assembled by `scripts/build-web-release.mjs`. It copies
the client output from `web/app/dist/client`, bundles
`web/app/dist/server/server.js` with esbuild, and copies
`scripts/prime-agent-web-launcher.mjs` as the packaged launcher. The runtime
dependencies remain external and are declared in the published package.

## Install paths

### npm package

```bash
npm install --global @qredence/fleet
cd /path/to/project
fleet-agent
```

The package supports macOS and Linux, requires Node.js `>=22.12.0`, and uses
Python 3.10 or newer for the managed IPython environment. `fleet-prime` is an
alias for the same launcher. `fleet-agent agent` delegates to the installed
Prime Agent terminal CLI.

### Source checkout

```bash
git clone https://github.com/Qredence/fleet-prime-agent.git
cd fleet-prime-agent
./fleet-prime.sh install
```

`install.sh` accepts an empty directory or an existing checkout of the
configured repository. It checks Git, Node, and npm, selects pnpm 11 or an
ephemeral configured pnpm version, installs the frozen workspace, builds the
web runtime, and writes a user-local `fleet-agent` shim. It reports an
existing `prime-agent` executable and leaves it untouched. The supported
overrides are `PRIME_AGENT_REPOSITORY_URL`,
`PRIME_AGENT_REPOSITORY_REF`, `PRIME_AGENT_PNPM_VERSION`, and
`PRIME_AGENT_SHIM_DIR`.

## Local-only by design

The packaged launcher binds to `127.0.0.1:3000` by default. Its
`--host` option accepts only `127.0.0.1`, `localhost`, or `::1`; port `0`
selects an ephemeral port. It rejects requests whose `Host` or `Origin` is
not loopback. There is no account system or remote deployment mode. The
[security page](security) explains why this local trust model is paired
with explicit workspace and artifact validation.

## Release process

CircleCI builds, checks, packages, smoke-tests, and publishes the npm package.
Changesets prepares release pull requests before the publish job. See the
[release pipeline](deployment--release-pipeline) for the job graph, credentials, retry
behavior, and artifact checks.
