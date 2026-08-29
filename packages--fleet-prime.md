# Fleet launcher

Active contributors: Mario Zechner, Zachary BENSALEM, kt, Kevin Thomas

`@qredence/fleet-prime` (`packages/fleet-prime/`) is the repo's only npm workspace member. It is not an upstream source checkout; it is a thin launcher package that pins the Prime Agent runtime tarballs, carries the production web bundle, and starts one of three entry points depending on what is available.

## Purpose

Give users a single installable artifact (`npm pack ./packages/fleet-prime`) that can:

1. Run the production web interface from the bundled TanStack Start server.
2. Fall back to the source Vite dev server when no production bundle exists.
3. Pass `fleet-agent agent ...` through to the upstream Prime Agent CLI resolved from `node_modules`.

It also serves as the dependency anchor for the runtime pin: its `prime-agent` tarball dependency must match `PRIME_AGENT_RUNTIME.json`, enforced by `npm run check`.

## Directory layout

```
packages/fleet-prime/
├── bin/fleet-prime.mjs      # launcher script (bin targets: fleet-agent, fleet-prime)
├── package.json             # pinned tarball dependencies, files: bin + dist
└── dist/web/                # gitignored production bundle (build output)
    ├── launcher.mjs         # copied from scripts/prime-agent-web-launcher.mjs
    ├── server/              # esbuild-bundled TanStack Start server (server.js)
    └── client/              # static client assets copied from web/app/dist/client
```

Only `bin/fleet-prime.mjs` and `package.json` are tracked in git; `dist/` is gitignored and produced by the release build.

## Key abstractions

| Concept | Where | Meaning |
| --- | --- | --- |
| `packageRoot` | `bin/fleet-prime.mjs` | Directory of the installed `prime-agent` package, resolved with `import.meta.resolve("prime-agent")` from `node_modules` |
| `launcher` | `bin/fleet-prime.mjs` | `dist/web/launcher.mjs`, the production web host |
| `viteCli` | `bin/fleet-prime.mjs` | `web/app/node_modules/vite/bin/vite.js`, the source-mode fallback |
| `PRIME_AGENT_WORKSPACE_ROOT` | `run()` in the bin script | Environment variable set to `process.cwd()` for every spawned child, telling the server where the user's workspace is |
| Runtime pin | `PRIME_AGENT_RUNTIME.json` | Manifest (package, version, tarball URL, SHA-256) that every dependency declaration must match |

## How it works

### The bin script

`bin/fleet-prime.mjs` (42 lines) picks an entry point in priority order:

1. `fleet-agent agent <args>` → spawns the upstream CLI at `<packageRoot>/dist/bundle/cli.js` with the remaining arguments. This is the passthrough to the stock Prime Agent terminal experience.
2. `dist/web/launcher.mjs` exists → production mode: spawns the bundled web host with all CLI args (e.g. `--host`, `--port`).
3. `web/app/node_modules/vite/bin/vite.js` exists → source mode: warns that the production bundle is not built and runs `vite dev` in `web/app`.
4. Otherwise → throws with "Run npm run build:web:release before launching this installation."

Every spawn goes through a shared `run()` helper that:

- Executes the entry point with `process.execPath` (the current Node binary), inheriting stdio.
- Injects `PRIME_AGENT_WORKSPACE_ROOT: process.cwd()` into the child environment, so the server resolves workspace paths against the directory the user launched from, not the package location.
- Forwards `SIGINT` and `SIGTERM` to the child once each. When the child exits from a signal, the launcher re-raises the same signal on itself to preserve shell exit semantics; otherwise it copies the child's exit code (default 1).

### The production web host

`dist/web/launcher.mjs` is a copy of `scripts/prime-agent-web-launcher.mjs`, a plain Node `http` server:

- Binds loopback only. Default host `127.0.0.1`, default port 3000; `--host` accepts only `127.0.0.1`, `localhost`, or `::1`, and rejects anything else at parse time.
- Validates every request's `Host` header (and `Origin` when present) against the loopback allowlist, returning 403 "Loopback requests only" otherwise.
- Serves static files from `dist/web/client/` with a traversal guard (`relative()` containment check) and a small content-type table; everything else is converted to a web `Request` and handed to the bundled TanStack Start server's `fetch` (imported from `./server/server.js`), including streaming bodies via `Readable.toWeb` and `set-cookie` header passthrough.
- Shuts down gracefully on signals, exiting 130 for SIGINT and 143 for SIGTERM.

### Building dist/web

`scripts/build-web-release.mjs` runs after `pnpm --dir web --filter @prime-agent/web build` (chained by the root `build:web:release` script):

1. Requires `web/app/dist/server/server.js` and `web/app/dist/client/` to exist, then wipes and recreates `packages/fleet-prime/dist/web/`.
2. Copies the client directory verbatim.
3. Bundles the server entry with esbuild: ESM, `platform: node`, `target: node22`, code splitting into `dist/web/server/`. The `external` list keeps runtime-critical packages unbundled: all dependencies declared by `packages/fleet-prime/package.json` (so the pinned tarballs resolve from `node_modules` at run time), plus `react`, `react-dom`, `use-sync-external-store`, `undici`, `zeromq`, `koffi`, and a few native/clipboard modules.
4. Copies `scripts/prime-agent-web-launcher.mjs` to `dist/web/launcher.mjs`.

`npm run release:pack` then runs `npm pack ./packages/fleet-prime`; the package's `files: ["bin", "dist"]` makes the packed tarball self-contained. See [Release pipeline](deployment--release-pipeline) for the full release flow.

### The runtime pin

`PRIME_AGENT_RUNTIME.json` at the repo root is the single source of truth for the engine version:

```json
{
  "package": "prime-agent",
  "version": "0.8.1",
  "tarball": "https://pub-728493de92a943e2a9b2d17b4719f318.r2.dev/releases/v0.8.1/prime-agent-0.8.1.tgz",
  "sha256": "46c24db1782dd31adc35d5c6cbcc75564faba6ced3bf2ccf03d836ee77134475"
}
```

`scripts/check-prime-agent-runtime.mjs` verifies the manifest and every place that references it. It runs first inside `npm run check` (as `check:runtime`):

| Check | Fails when |
| --- | --- |
| Manifest shape | `package` is not `prime-agent`, the version is not semver, the tarball URL does not end in `prime-agent-<version>.tgz`, or the sha256 is not a 64-hex digest |
| `packages/fleet-prime/package.json` | `dependencies["prime-agent"]` differs from the manifest tarball URL |
| `web/server/package.json` | same pin mismatch |
| `package-lock.json` | missing `node_modules/prime-agent` entry, or its `version`/`resolved` disagree with the manifest |
| `web/pnpm-lock.yaml` | missing `specifier: <tarball>` or `prime-agent@<tarball>` resolution entries |
| Optional download check | with `PRIME_RUNTIME_VERIFY_TARBALL=1`, fetches the tarball and verifies SHA-256 against the manifest and SHA-512 against the lockfile `integrity` field |

The fleet-prime package pins three tarballs at matching R2 release URLs: `prime-agent`, `@earendil-works/pi-agent-core`, and `@earendil-works/pi-ai`. `web/server` pins the same three. The manifest governs only the `prime-agent` URL; the companion tarballs ship inside the same release and are reviewed manually during upgrades. React (`19.2.7`), `react-dom`, and `use-sync-external-store` are pinned as exact dependencies because the esbuild-bundled server leaves them external and shares them with the engine at run time.

To upgrade the runtime: bump `PRIME_AGENT_RUNTIME.json`, update the tarball URLs in `packages/fleet-prime/package.json` and `web/server/package.json`, run `npm install` plus `pnpm --dir web install` to refresh both lockfiles, then `npm run check` (runtime cross-check, web typechecks) and the adapter parity tests in `web/server`. Engine behavior changes belong upstream, never patched here.

## Integration points

- Root `package.json` exposes both bin names, `fleet-agent` and `fleet-prime`, pointing at `bin/fleet-prime.mjs`. The source installer (`install.sh` + `fleet-prime.sh`) links a `fleet-agent` shim into `~/.local/bin` and never clobbers a user's existing `prime-agent` binary.
- `web/app`'s production build output is the input to `build-web-release.mjs`; the launcher package does not build anything itself.
- The web server spawned by the launcher connects to the pinned engine exactly as in development: [web/server](web-server/index.md) owns the daemon connection and adapter logic.
- [Web protocol](packages--web-protocol) types are what the bundled server emits; the launcher does not touch them directly.

## Entry points for modification

| Change | Where |
| --- | --- |
| New engine version | `PRIME_AGENT_RUNTIME.json`, both `package.json` tarball pins, lockfiles; verify with `check-prime-agent-runtime.mjs` |
| Launcher CLI behavior (args, signals, env) | `packages/fleet-prime/bin/fleet-prime.mjs` |
| Production host (binding, static serving, security checks) | `scripts/prime-agent-web-launcher.mjs` (copied to `dist/web/launcher.mjs` at build time) |
| Bundle externals or output layout | `scripts/build-web-release.mjs` |
| Release packing | root `release:pack` script, `files` field in `packages/fleet-prime/package.json` |

## Key source files

| File | Role |
| --- | --- |
| `packages/fleet-prime/bin/fleet-prime.mjs` | Launcher entry-point selection, spawn, signal forwarding |
| `packages/fleet-prime/package.json` | Pinned tarball dependencies, bin entries, packed `files` |
| `PRIME_AGENT_RUNTIME.json` | Runtime pin manifest |
| `scripts/check-prime-agent-runtime.mjs` | Manifest/lockfile cross-check, optional hash verification |
| `scripts/build-web-release.mjs` | esbuild server bundle, client copy, launcher assembly |
| `scripts/prime-agent-web-launcher.mjs` | Loopback production HTTP host with static client serving |

## Related

- [Packages overview](packages) for the workspace split
- [Web server](web-server/index.md) for what the bundled server does at run time
- [Release pipeline](deployment--release-pipeline) for packing and publishing
- [Security](security) for the loopback-only posture and threat model
