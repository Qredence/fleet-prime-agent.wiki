# Getting started

Fleet Prime runs on macOS and Linux with Node.js 22.12.0 or later. The managed
IPython environment also needs Python 3.10 or later. The minimum versions and
launch commands are documented in `README.md` and
`packages/fleet-web/README.md`.

## Run the published launcher

Install the public package:

```bash
npm install --global @qredence/fleet
```

Run it from the project directory the agent should use:

```bash
cd /path/to/project
fleet-agent
```

Open the loopback URL printed by the launcher. Add a provider under
**Settings → Providers**, or use `/login`, then choose a model in the
composer. `fleet-prime` is an alias for `fleet-agent`.

The launcher accepts the terminal entry point:

```bash
fleet-agent agent
```

`packages/fleet-web/bin/fleet-prime.mjs` forwards that mode to the installed
Prime Agent CLI. It starts the web bundle when one is present and falls back to
the source Vite server only for an unbuilt checkout.

## Install and run from source

Clone the repository and run the source installer:

```bash
git clone https://github.com/Qredence/fleet-prime-agent.git
cd fleet-prime-agent
./fleet-prime.sh install
```

`install.sh` refuses to clone into a non-empty directory unless it is already
the expected repository. It checks Git, Node.js, and npm, installs a supported
pnpm version, installs the frozen workspace, builds the release web runtime,
and writes a user-writable `fleet-agent` shim. The installer behavior is
covered by `scripts/check-source-installer.mjs`.

## Develop the workspace

Install dependencies from the repository root:

```bash
pnpm install
```

Start the web application:

```bash
pnpm run dev:web
```

The development server listens on port 3000. The script is defined in the root
`package.json` and delegates to the `dev` script in `web/app/package.json`.
The UI uses the current working directory as the default project unless
`PRIME_AGENT_WORKSPACE_ROOT` provides an explicit root.

Build the production web bundle:

```bash
pnpm run build:web:release
```

This runs the web build, the client bundle check, and
`scripts/build-web-release.mjs`, which bundles the server launcher into the
package distribution.

## Validate changes

The primary static gate is:

```bash
pnpm run check
```

It verifies the runtime pin, Biome checks, browser/runtime boundaries, the
source installer, design rendering checks, and workspace typechecks. Focused
commands include:

```bash
pnpm --filter @prime-agent/web-server exec vitest run src/__tests__/prime-bridge.test.ts
pnpm --filter @prime-agent/web test
pnpm run test:web
pnpm run test:release
```

Use the owning package for a changed test. `CONTRIBUTING.md`,
`docs/guides/tmux-testing.md`, and `docs/guides/react-doctor.md` describe the
contributor and optional audit workflows.

## Local behavior and safety

The production launcher binds to loopback and rejects non-loopback host or
origin requests. Fleet has no user authentication in this local mode; anyone
who can reach the loopback port is trusted with the workspace. The web process
can run model-generated commands with the user's permissions, so use trusted
repositories and review changes. See `SECURITY.md` and
`droid-wiki/security.md` after generation for the detailed boundary.

## Next steps

- Read [architecture](overview--architecture) before changing package boundaries.
- Read [testing](how-to-contribute--testing) before adding behavior.
- Read [the configuration reference](reference--configuration) for
  runtime and workspace environment variables.
