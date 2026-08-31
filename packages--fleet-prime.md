# Launcher package

**Active contributors:** Zachary BENSALEM

## Purpose

`packages/fleet-prime` is the published npm package `@qredence/fleet`: a thin launcher that installs the pinned upstream Prime Agent engine plus the prebuilt Fleet web runtime, and starts the local web interface with one command. It contains no product code of its own — no engine source, no UI source — only the `bin/fleet-prime.mjs` entry, the release-assembled `dist/web` tree, and the dependency pins. The engine is never vendored or republished; it is consumed as a checksum-pinned tarball from the runtime manifest (see [runtime pin](overview--glossary)).

## Key abstractions

- Bins `fleet-agent` and `fleet-prime` (`packages/fleet-prime/package.json` `bin` field) — both point at `packages/fleet-prime/bin/fleet-prime.mjs`; `fleet-prime` is the human-facing alias, `fleet-agent agent` exposes the upstream CLI.
- `bin/fleet-prime.mjs` — the entry script: `agent` passthrough, bundled-launcher dispatch, and source-dev fallback.
- `dist/web/launcher.mjs` — copied from `scripts/prime-agent-web-launcher.mjs` by the release build; the HTTP front door (args, loopback policy, static serving, web-server delegation).
- `PRIME_AGENT_RUNTIME.json` — the runtime pin: package name, version, tarball URL, and SHA-256. Currently `prime-agent@0.8.1` hosted on Qredence's R2 mirror.
- `scripts/build-web-release.mjs` — assembles `dist/web` from the web build output.
- `scripts/check-prime-agent-runtime.mjs` — manifest validation and cross-checks (with optional tarball hash verification).
- `scripts/check-web-release.mjs` — the release smoke test: pack → isolated install → boot → HTTP checks.

## How it works

### Entry script

`packages/fleet-prime/bin/fleet-prime.mjs` resolves the installed `prime-agent` package root through `import.meta.resolve("prime-agent")`, then dispatches on `process.argv[2]`:

- `agent` — spawns the upstream CLI (`<prime-agent>/dist/bundle/cli.js`) with all remaining arguments, preserving the caller's working directory and exporting `PRIME_AGENT_WORKSPACE_ROOT` set to the current directory. This is how `fleet-agent agent` becomes the stock Prime Agent CLI.
- Otherwise, if `dist/web/launcher.mjs` exists (a normal installed release), spawn it with all arguments.
- Otherwise, if the source workspace's Vite CLI is present (`web/app/node_modules/vite/bin/vite.js`), warn ("production bundle is not built") and run `vite dev` in `web/app` — a development fallback, not a distribution path.
- Otherwise, fail with "Fleet Prime is not built. Run pnpm run build:web:release before launching this installation."

In all spawn cases the child inherits stdio, `SIGINT`/`SIGTERM` are forwarded, and the parent's exit code mirrors the child's.

### Launcher boot sequence

`scripts/prime-agent-web-launcher.mjs` (shipped as `dist/web/launcher.mjs` next to the bundled server) parses `--host`/`--port` in both `--flag value` and `--flag=value` forms, plus `--help`/`-h` (usage: `fleet-prime [--host <host>] [--port <port>]`). Defaults are `127.0.0.1:3000`. Security posture is loopback-only: accepted hosts are `127.0.0.1`, `localhost`, and `::1` only, and every request is filtered by `isAllowedRequest` — both the `Host` header and, when present, the `Origin` header must be loopback, otherwise the server answers 403 "Loopback requests only". The port must be an integer 0–65535 (port `0` picks an ephemeral port, which the smoke test uses).

After `listen` resolves, it prints `Fleet Prime interface: http://<host>:<port>` — the launcher prints this URL; it does not open a browser itself (the README tells users to open it). Requests then split in two: paths that resolve to a real file under `dist/web/client` (with a path-traversal guard on the resolved relative path) are streamed as static files with a small content-type map; everything else is converted into a fetch `Request` and handed to the esbuild-bundled web server's `fetch` handler (`dist/web/server/server.js`), with response headers, multi-value cookies, and streamed bodies mapped back onto the Node response. `SIGINT`/`SIGTERM` close the server (`closeIdleConnections` included) with exit codes 130/143.

```mermaid
graph TD
    U["fleet-prime / fleet-agent"] --> BIN["bin/fleet-prime.mjs"]
    BIN -->|"agent ...args"| CLI["prime-agent dist/bundle/cli.js<br/>PRIME_AGENT_WORKSPACE_ROOT=cwd"]
    BIN -->|"default"| L["dist/web/launcher.mjs"]
    L --> ARGS["--host / --port<br/>loopback-only defaults 127.0.0.1:3000"]
    ARGS --> HTTP["node:http server"]
    HTTP -->|"static file under dist/web/client"| S["streamed asset"]
    HTTP -->|"everything else"| WS["dist/web/server/server.js<br/>esbuild-bundled web server fetch"]
    WS --> D["Prime Agent daemon<br/>pinned runtime"]
```

### dist/web assembly

`scripts/build-web-release.mjs` expects `web/app`'s build output (`web/app/dist/server/server.js` and `web/app/dist/client`) and refuses to run without it (run `pnpm --filter @prime-agent/web build` first, or the umbrella `pnpm run build:web:release`). It wipes `packages/fleet-prime/dist/web`, copies the client build to `dist/web/client`, esbuild-bundles the server entry to `dist/web/server` (ESM, `node22` target, code splitting), and copies the launcher script to `dist/web/launcher.mjs`. The bundle externalizes everything the published package will install: every dependency in `packages/fleet-prime/package.json` (plus `@scope/*` subpaths), `prime-agent`, and the heavy native/duplicated runtime deps (`@mariozechner/clipboard`, `@silvia-odwyer/photon-node`, `debug`, `hosted-git-info`, `koffi`, `react`/`react-dom` and subpaths, `use-sync-external-store`, `undici`, `zeromq`) — which is why the package pins `react`, `react-dom`, and `use-sync-external-store` as real dependencies.

### Runtime pin

`PRIME_AGENT_RUNTIME.json` pins the engine:

```json
{
  "package": "prime-agent",
  "version": "0.8.1",
  "tarball": "https://pub-728493de92a943e2a9b2d17b4719f318.r2.dev/releases/v0.8.1/prime-agent-0.8.1.tgz",
  "sha256": "46c24db1782dd31adc35d5c6cbcc75564faba6ced3bf2ccf03d836ee77134475"
}
```

`scripts/check-prime-agent-runtime.mjs` (the `check:runtime` step inside `pnpm run check`) validates the manifest shape (name must be `prime-agent`, strict semver, tarball path must end in `prime-agent-<version>.tgz`, lowercase 64-hex sha256) and cross-checks the pin everywhere it must agree: `packages/fleet-prime/package.json` and `web/server/package.json` must depend on exactly that tarball URL, and `pnpm-lock.yaml` must carry the matching specifier plus a resolution entry with an `integrity`. With `PRIME_RUNTIME_VERIFY_TARBALL=1` (set by the CircleCI release job) it additionally downloads the tarball and verifies both the manifest SHA-256 and the lockfile sha512 integrity against the bytes. The same three tarballs — `prime-agent`, `@earendil-works/pi-agent-core`, `@earendil-works/pi-ai`, all `v0.8.1` from the R2 mirror — are the package's pinned runtime dependencies.

### Packaging and release

The package publishes `bin` and `dist` only (`files` field), requires `node >=22.12.0`, and publishes with `access: public`. The in-repo `version` field is a placeholder; the CircleCI release job stamps the real version from the `v*` tag (`pnpm --dir packages/fleet-prime version "$RELEASE_VERSION" --no-git-tag-version`) before packing. The full flow — build with tarball verification, pack, smoke test, npm publish via trusted publishing, GitHub release with SHA256SUMS — is described in [release pipeline](deployment--release-pipeline) and `docs/guides/releasing.md`.

### Release smoke test

`scripts/check-web-release.mjs` is the gate before publish. It packs `packages/fleet-prime` with pnpm (or accepts `--package <tarball>`), installs the tarball globally into a temporary npm prefix, asserts the installed layout (`bin/fleet-prime`, `bin/fleet-agent`, `dist/web/launcher.mjs`, `dist/web/server/server.js`), then boots the installed `bin/fleet-prime` with `--host 127.0.0.1 --port 0` in a throwaway workspace. It waits up to 60s for the `Fleet Prime interface:` URL, then verifies:

- `GET /` returns 200,
- `GET /api/health` returns `{ ok: true }`,
- `GET /api/workspace/tree` reports the temp workspace root (matched by display label, not realpath),
- one discovered client JS asset from `dist/web/client` loads over HTTP.

Finally it sends `SIGTERM` and requires a clean shutdown (exit code 143 or the signal itself) and scans the server output for module-not-found errors, catching missing externals in the esbuild bundle. Temp pack/prefix/workspace directories are always cleaned up.

## Integration points

- [Web server](packages--web-server) — the `web/server` bundle shipped inside `dist/web/server`, which owns the daemon bridge and HTTP routes.
- [Web app](packages--web-app) — the client build copied into `dist/web/client`.
- [Release pipeline](deployment--release-pipeline) — CircleCI build/pack/smoke/publish flow that produces and ships this package.
- [Runtime pin / glossary](overview--glossary) — the `PRIME_AGENT_RUNTIME.json` model and the R2 mirror.
- [Getting started](overview--getting-started) — user-facing install and first-run instructions (`npm install -g @qredence/fleet`, `fleet-agent`).
- [Upstream runtime guide](how-to-contribute--development-workflow) — how to upgrade the pin safely (`docs/guides/upstream-runtime.md`).

## Entry points for modification

- Launcher behavior (flags, loopback policy, static serving): edit `scripts/prime-agent-web-launcher.mjs` — `dist/web/launcher.mjs` is a build copy, never edit it directly.
- Bundle contents or externals: `scripts/build-web-release.mjs`; anything added to the externals list must appear as a dependency in `packages/fleet-prime/package.json`.
- Upgrading the engine: update `PRIME_AGENT_RUNTIME.json` plus the three dependency pins in `packages/fleet-prime/package.json` and `web/server/package.json`, re-run `pnpm install`, and let `pnpm run check` verify the cross-checks (see `docs/guides/upstream-runtime.md`).
- Bin dispatch (new subcommands): `packages/fleet-prime/bin/fleet-prime.mjs`.

## Key source files

| File | Purpose |
| --- | --- |
| `packages/fleet-prime/package.json` | Package metadata: bins, files, engines, pinned runtime tarball deps. |
| `packages/fleet-prime/bin/fleet-prime.mjs` | Entry dispatch: `agent` passthrough, launcher, dev fallback, not-built error. |
| `packages/fleet-prime/README.md` | Install/usage: npm install, `fleet-agent`, provider setup, `fleet-prime` alias. |
| `packages/fleet-prime/LICENSE` | MIT (joint copyright: Mario Zechner, Prime Intellect, Qredence). |
| `scripts/prime-agent-web-launcher.mjs` | Launcher source: args, loopback policy, static client serving, server delegation. |
| `scripts/build-web-release.mjs` | Assembles `dist/web` (client copy, esbuild server bundle, launcher copy). |
| `scripts/check-prime-agent-runtime.mjs` | Runtime manifest validation, pin cross-checks, optional tarball hash verify. |
| `scripts/check-web-release.mjs` | Release smoke test: pack, isolated install, boot, HTTP checks, clean shutdown. |
| `PRIME_AGENT_RUNTIME.json` | The pinned engine version, R2 tarball URL, and SHA-256. |
| `docs/guides/releasing.md` | Release steps, trusted publishing setup, bootstrap notes. |
| `docs/guides/web-interface.md` | Stack boundaries and the runtime-pin rule this package implements. |
