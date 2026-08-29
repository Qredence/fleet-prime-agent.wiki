# Configuration

Active contributors: Zachary BENSALEM, kt

Every configuration surface Fleet Prime Agent exposes: environment variables read by the server and launcher, the engine state files under `~/.prime/agent/`, the repository's own config files, and the production launcher flags. The wire contract itself is documented in [Data models](reference--data-models) and [Web API](api--web-api).

## Environment variables

### Server (web/server)

| Variable | Read by | Effect |
| --- | --- | --- |
| `PRIME_BRIDGE_DEBUG` | `web/server/src/prime-bridge.ts`, `web/server/src/handlers/chat.ts` | Set to `1` to write truncated per-session event traces (connection events, chat handler frames) to stderr |
| `PRIME_AGENT_SESSION_DIR` | `web/server/src/daemon-runtime.ts` | First in the session-store resolution order for `sessionDirectoryForCwd`; relative values resolve against the session cwd, `~/` expands to the home directory |
| `PRIME_AGENT_CODING_AGENT_SESSION_DIR` | `web/server/src/daemon-runtime.ts` | Legacy alias checked after `PRIME_AGENT_SESSION_DIR` |
| `PRIME_AGENT_WORKSPACE_ROOT` | `web/server/src/workspace-root.ts` | Overrides the workspace root used as the default agent cwd and file-tree root. Without it, the server walks up from `process.cwd()` to the nearest `.git` directory |
| `PRIME_AGENT_CODING_AGENT_DIR` | engine (`getAgentDir()` in the pinned `prime-agent` tarball) | Relocates the entire `~/.prime/agent/` config directory (used by the installer smoke check `scripts/check-source-installer.mjs` to isolate state) |

`PRIME_AGENT_WORKSPACE_ROOT` is also set by the launcher bin itself: `packages/fleet-prime/bin/fleet-prime.mjs` exports it as `process.cwd()` of the directory `fleet-agent` was started in, so the production web host treats the launch directory as the workspace root even though the Vite/server process cwd differs.

### Browser (web/app)

| Variable | Read by | Effect |
| --- | --- | --- |
| `VITE_FLEET_PI_CHAT_RUNTIME_URL` | `web/app/src/lib/pi/chat-runtime-url.ts` | Optional remote runtime base URL. When set, browser requests to `/api/health`, `/api/chat`, `/api/projects`, and `/api/workspace` are prefixed with it instead of hitting the same origin. Trailing slash is stripped; unset means same-origin |

Vite only exposes `VITE_`-prefixed variables; the app's `web/app/vite.config.ts` sets `envDir` to `web/app`, so `.env`/`.env.local` files belong there (and are excluded from watch).

### Installer (install.sh)

All four are optional overrides for testing or pinned source installs, documented in the `install.sh --help` text:

| Variable | Default | Effect |
| --- | --- | --- |
| `PRIME_AGENT_REPOSITORY_URL` | `https://github.com/Qredence/fleet-prime-agent.git` | Repository cloned when the target directory is empty |
| `PRIME_AGENT_REPOSITORY_REF` | `main` | Branch or tag passed to `git clone --branch` |
| `PRIME_AGENT_PNPM_VERSION` | `11.15.1` | pnpm version used through `npm exec` when no pnpm 11 is on PATH (system pnpm 11 is preferred when present) |
| `PRIME_AGENT_SHIM_DIR` | `~/.local/bin` | Directory the `fleet-agent` shim script is written into; the installer falls back to a per-user tmpdir if `$HOME` is not writable |

The installer also rejects directories that are neither empty nor an existing checkout of the Qredence/fleet-prime-agent repository, and requires Node.js >= 22.8.0.

### Release tooling

| Variable | Read by | Effect |
| --- | --- | --- |
| `PRIME_RUNTIME_VERIFY_TARBALL` | `scripts/check-prime-agent-runtime.mjs` | Set to `1` to download the pinned tarball and verify its SHA-256 against `PRIME_AGENT_RUNTIME.json` plus its SHA-512 against `package-lock.json` integrity |

## Engine state files under `~/.prime/agent/`

The engine's config directory is `~/.prime/agent/` by default (`getAgentDir()` in the pinned runtime; relocatable via `PRIME_AGENT_CODING_AGENT_DIR`). Fleet reaches it exclusively through the singletons in `web/server/src/prime-config.ts` (`AuthStorage`, `ModelRegistry`, `SettingsManager`, `DefaultResourceLoader`, `ProjectRegistry`). The directory is created with mode `0o700`; secrets inside with `0o600`.

| Path | Owner | Contents |
| --- | --- | --- |
| `settings.json` | engine `SettingsManager` | Global agent settings. `SettingsManager.create(cwd)` also reads `<cwd>/.prime/agent/settings.json`, and deep-merges both with project settings taking precedence. Fleet caches one instance per unique cwd (`settingsFor(cwd)`) and rebinds the process default on "Open project folder" (`setDefaultCwd`). Relevant field for Fleet: `sessionDir` (see session store resolution below) |
| `auth.json` | engine `AuthStorage` | Credential map keyed by provider ID: API keys and OAuth credentials (`data[provider]`), written under a file lock. Sources resolved in order at runtime: CLI `--api-key` overrides, prime CLI config, stored `auth.json` entry, environment variables, then a fallback resolver for custom provider keys from `models.json`. The Settings UI writes it through the `/api/chat/providers` handler, then calls `reloadAuth()` |
| `models.json` | engine `ModelRegistry` + `web/server/src/custom-provider-store.ts` | Custom provider definitions merged with built-in models. Shape (preserved verbatim on upsert): |

```json
{
  "providers": {
    "custom+mylab": {
      "name": "My Lab",
      "baseUrl": "https://api.example.com/v1",
      "api": "openai-chat-completions",
      "apiKey": "CUSTOM_MYLAB_API_KEY",
      "models": [{ "id": "my-model", "name": "My Model" }]
    }
  }
}
```

`apiKey` follows the engine convention: an environment variable name (the store derives `CUSTOM_<SLUG>_API_KEY` or `OPENAI_CHAT_COMPLETIONS_<SLUG>_API_KEY` from the provider ID), `!command`, or rarely a literal key; the secret itself lives in `auth.json`. The parser tolerates `//` line comments and trailing commas. The `api` value `google-genai` from the Settings UI is stored as `google-generative-ai` (`storedApiForCustomProvider`).

| Path | Owner | Contents |
| --- | --- | --- |
| `fleet-projects.json` | `web/server/src/project-registry.ts` | Fleet's project registry. Full shape in [Data models](reference--data-models) |
| `sessions/<sessionId>.jsonl` | engine `SessionManager` | Session transcripts, one JSON entry per line (upstream-owned format; versions migrate V1→V3+ inside the engine). Session IDs are UUIDv7. Fleet reads them via the daemon's `list` request and `SessionManager.openAsync` for history/rename/fork, never by parsing the format itself |
| `session-artifacts/<sessionId>/presentation.json` | `web/server/src/prime-agent-presentation.ts` | Fleet-owned session presentation sidecar (`PrimeAgentSessionPresentation`), atomically rewritten via temp file |
| `session-attachments/<sessionId>/` | `web/server/src/managed-attachments.ts` | Uploaded attachment blobs plus per-attachment metadata JSON (see [Data models](reference--data-models)) |
| `session-plan-presentations/<sessionId>/presentations.json` | `web/server/src/managed-plan-presentations.ts` | Durable plan-mode presentation records keyed by `assistantMessageId` |
| `kernel-venv/` | engine `IpythonKernelProvisioner` | Managed Python venv for the IPython kernel. Fleet pre-warms it lazily per cwd with a 30s timeout (`PrimeBridge.ensureKernelReady`); failures turn `/api/chat` into 503s. On a broken bootstrap the engine instructs removing `~/.prime/agent/kernel-venv` so it rebuilds |
| `<tmpdir>/prime-agent-<uid>/daemon.sock` | engine daemon | Unix socket of the resident daemon Fleet attaches to (`defaultDaemonSocketPath()` in `web/server/src/daemon-runtime.ts`). Created mode `0o600` in a mode `0o700` directory, with a `proper-lockfile` lease to detect stale owners. Fleet only accepts a daemon whose hello reports the pinned `DAEMON_PROTOCOL_NAME@DAEMON_PROTOCOL_VERSION`; a non-pinned daemon holding the socket is an error, not a fallback |

## Repository config files

| File | Role |
| --- | --- |
| `PRIME_AGENT_RUNTIME.json` | The runtime pin manifest: `{ "package": "prime-agent", "version", "tarball", "sha256" }`. `scripts/check-prime-agent-runtime.mjs` validates the version format and that `tarball` ends with `/prime-agent-<version>.tgz`, then cross-checks the tarball URL against `packages/fleet-prime/package.json`, `web/server/package.json`, `package-lock.json` (version + resolved URL), and `web/pnpm-lock.yaml` (specifier + resolution). Runs first in `npm run check` (`check:runtime`). Schema: |

```json
{
  "package": "prime-agent",
  "version": "0.8.1",
  "tarball": "https://pub-728493de92a943e2a9b2d17b4719f318.r2.dev/releases/v0.8.1/prime-agent-0.8.1.tgz",
  "sha256": "46c24db1782dd31adc35d5c6cbcc75564faba6ced3bf2ccf03d836ee77134475"
}
```

| File | Role |
| --- | --- |
| `biome.json` | Biome 2.5.5: `recommended` lint preset with targeted rule overrides (e.g. `noExplicitAny` off, `useConst` error), formatter with tabs, indent width 3, line width 120, and a `files.includes` allowlist scoped to `packages/*/src`, `web/*/src`, excluding generated files (`routeTree.gen.ts`, `models.generated.ts`) |
| `doctor.config.jsonc` | react-doctor waivers: one global file ignore (`app/prime-agent-visualization.html`) plus per-file rule overrides with inline justification comments (multi-component registries, cleanup false positives, reserved UI surfaces) |
| `web/pnpm-workspace.yaml` | pnpm 11 settings for the web workspace: the four `packages` members, supply-chain policy (`minimumReleaseAge: 10080`, `trustPolicy: no-downgrade` with documented exclusions, `blockExoticSubdeps: false` for the R2 tarball chain), `allowBuilds` gating (`esbuild`, `zeromq`, `@openuidev/lang-core`, and the `prime-agent` tarball allowed; `koffi`, `protobufjs`, `@google/genai` blocked), `publicHoistPattern` for the Vite/TanStack/Tailwind toolchain, and `overrides` (`shiki: 4.4.2`, `nanoid: ^3.3.18` for GHSA-2v37-7h3g-55p8) |
| `.npmrc` | Root npm only: `min-release-age=7` (supply-chain cooldown, requires npm >= 11.10; urgent patches via `npm install --min-release-age=0 <pkg>`) |
| `tsconfig.base.json`, `tsconfig.json` | Root TypeScript setup: ES2022/Node16, strict, noEmit. Note the root tsconfig's `paths` and `include` still reference deleted vendored packages (`packages/ai`, `packages/tui`, `packages/agent`, `packages/coding-agent`); they are inert leftovers from the de-vendor migration |
| `web/{app,server,design,protocol}/tsconfig.json` | Per-package configs: ES2022, strict, `moduleResolution: bundler`, `noEmit`. `web/app` and `web/server` map `@prime-agent/web-protocol` to `../protocol/src/*` so typechecks run against protocol sources. `web/app` additionally includes `playwright/**/*.ts` and the Vite/Vitest configs |
| `package.json` (root) | `"engines": { "node": ">=22.8.0" }`, npm workspace `packages/fleet-prime`, check/release scripts, tooling devDependencies (see [Dependencies](reference--dependencies)) |
| `web/package.json` | `"packageManager": "pnpm@11.15.1"` pin for the web workspace |
| `.husky/pre-commit` | Runs `npm run check`, then re-stages files that Biome's `--write` modified during the check |
| `.github/dependabot.yml` | Weekly npm (root, `/web`), github-actions, with `cooldown.default-days: 7`; see [Dependencies](reference--dependencies) |

## Launcher flags

The production host is `scripts/prime-agent-web-launcher.mjs` (bundled into `dist/web/launcher.mjs` and started by `fleet-agent`). It accepts:

| Flag | Default | Effect |
| --- | --- | --- |
| `--host <host>` or `--host=<host>` | `127.0.0.1` | Bind address. Restricted to loopback: `127.0.0.1`, `localhost`, `::1` are the only accepted values, anything else throws before binding |
| `--port <port>` or `--port=<port>` | `3000` | TCP port, validated as an integer 0-65535 |
| `--help`, `-h` | | Prints usage |

The loopback restriction is enforced twice. `parseHost` rejects non-loopback bind targets, and every request passes `isAllowedRequest`, which requires a `Host` header whose hostname is loopback and, when an `Origin` header is present, a loopback origin as well. Non-loopback requests get `403 Loopback requests only`. Unknown flags throw. `fleet-agent agent [...]` instead passes arguments through to the pinned upstream CLI (`dist/bundle/cli.js`). The dev fallback in `web/app/vite.config.ts` also binds `127.0.0.1` on port 3000.

## Related

- [Data models](reference--data-models): the JSON shapes this page references
- [Dependencies](reference--dependencies): runtime pin verification chain
- [Security](security): loopback-only posture and sandboxing
- [fleet-prime launcher](packages--fleet-prime): how the launcher bin resolves the pinned runtime
