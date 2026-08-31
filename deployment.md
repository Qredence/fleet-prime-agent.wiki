# Deployment

**Active contributors:** Zachary BENSALEM, Mario Zechner

Fleet is a local tool, so "deployment" means one thing: publishing the `@qredence/fleet` npm package. Nothing is hosted. There is no server fleet, no database, no SaaS endpoint — the product runs entirely on the user's machine, and the only shared infrastructure is npm itself and the R2 mirror that serves the pinned engine tarballs.

## What gets deployed

A single npm package: [`@qredence/fleet`](packages--fleet-prime). It contains:

- the `fleet-agent` and `fleet-prime` launcher bins (both point at `bin/fleet-prime.mjs`)
- `dist/web/client/` — the built TanStack Start client bundle
- `dist/web/server/` — the esbuild-bundled `web/server` handlers (`server.js`)
- `dist/web/launcher.mjs` — the Node HTTP launcher that serves static files and forwards every other request to the bundled handlers
- a dependency on the stock `prime-agent` engine as a **checksum-pinned tarball URL** from `PRIME_AGENT_RUNTIME.json` (engine 0.8.1, SHA-256 verified, served from Qredence's R2 mirror) — the engine is never republished by Fleet

The package installs the engine as a normal npm dependency at install time, so `npm install -g @qredence/fleet` fetches the pinned tarball and verifies it against the lockfile integrity on the user's machine.

## Install paths

1. **npm package (primary).** `npm install -g @qredence/fleet`, then run `fleet-agent` (or the `fleet-prime` alias) from the project directory you want the agent to work in. That directory becomes the workspace root; the launcher binds to it for the lifetime of the process.
2. **Source install (development).** `install.sh` clones or reuses a checkout of `Qredence/fleet-prime-agent`, runs `pnpm install --frozen-lockfile` and `pnpm run build` with the unified pnpm workspace, and writes a tiny `fleet-agent` exec shim (default `~/.local/bin/fleet-agent`) that delegates to the checkout's `fleet-prime.sh`. Env overrides (`PRIME_AGENT_REPOSITORY_URL`, `PRIME_AGENT_REPOSITORY_REF`, `PRIME_AGENT_PNPM_VERSION`, `PRIME_AGENT_SHIM_DIR`) exist for pinned installs and testing. The installer refuses to touch an existing `prime-agent` on the PATH.

Requirements: Node.js >= 22.12.0 (enforced by `engines` and checked by the installer), Python 3.10+ for the managed IPython kernel, and git for the source-install path. pnpm 11 is needed for source installs (the installer bootstraps it via `npm exec` if missing).

The build and publish steps themselves are automated end to end; see the [release pipeline](deployment--release-pipeline) for the as-built runbook and required one-time setups.

## Local-only by design

Fleet binds to loopback and stays there:

- the launcher's default host is `127.0.0.1`, and `--host` rejects anything that is not `127.0.0.1`, `localhost`, or `::1`
- every request is filtered by the `Host` header (and `Origin` when present) against the same loopback allowlist; anything else gets `403 Loopback requests only`
- there are **no accounts, no auth, and no tokens** for the web UI — the trust model is "same user, same machine". The agent executes model-generated code with your user permissions; the [security model](security) explains the boundaries that does and does not imply

If the process can listen on `0.0.0.0`, it is misconfigured — the launcher will refuse before it ever opens a socket.
