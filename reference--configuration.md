# Configuration

**Active contributors:** Mario Zechner, kt, Zachary BENSALEM

Every knob verified against the code on `main`. Defaults are stated where the code declares them.

## Environment variables

| Name | Consumer | Purpose | Default |
| --- | --- | --- | --- |
| `PRIME_AGENT_WORKSPACE_ROOT` | `web/server/src/workspace-root.ts` | Overrides the workspace root the UI treats as repo root (tree, file API, new sessions). Otherwise Fleet walks up from the start directory to the nearest `.git`. | Nearest `.git` ancestor of the server's cwd |
| `PRIME_AGENT_SESSION_DIR` | `web/server/src/daemon-runtime.ts` (`sessionDirectoryForCwd`) | Overrides the persistent session store directory. | `<agent dir>/sessions` (`~/.prime/agent/sessions`) |
| `PRIME_AGENT_CODING_AGENT_SESSION_DIR` | Same, checked second | Second accepted name for the same override. | Same as above |
| `PRIME_RUNTIME_VERIFY_TARBALL` | `scripts/check-prime-agent-runtime.mjs` | `=1` downloads the pinned runtime tarball and verifies its SHA-256 against `PRIME_AGENT_RUNTIME.json` and its SHA-512 against the pnpm lockfile. | Unset (manifest cross-checks only, no download) |
| `PRIME_BRIDGE_DEBUG` | `web/server/src/handlers/chat.ts`, `web/server/src/prime-bridge.ts` | `=1` writes per-turn bridge/session debug lines to stderr. | Unset |
| `VITE_FLEET_PI_CHAT_RUNTIME_URL` | `web/app/src/lib/pi/chat-runtime-url.ts` | Client-side base URL redirect for runtime API paths (`/api/health`, `/api/chat`, `/api/projects`, `/api/workspace` prefixes) when the UI and runtime are served separately. | Empty (same-origin) |

Note: `PRIME_PROVIDER_ENV_MAP` (`web/server/src/prime-provider-env-map.ts`) is a TypeScript constant, not an environment variable — it maps built-in provider ids to their credential env var names (e.g. `openai` → `OPENAI_API_KEY`) to label the Settings credential fields, mirrored from pi-ai's private `envMap`.

## Repo config files

| Path | What it controls |
| --- | --- |
| `PRIME_AGENT_RUNTIME.json` | The engine pin: `package` (`prime-agent`), `version` (`0.8.1`), release `tarball` URL (Qredence's R2 mirror), and `sha256`. `scripts/check-prime-agent-runtime.mjs` (run by `pnpm run check` as `check:runtime`) cross-checks the `prime-agent` dependency in `packages/fleet-prime/package.json` and `web/server/package.json` and the lockfile specifier against it. |
| `pnpm-workspace.yaml` | Workspace globs (5 packages), `minimumReleaseAge: 10080` (7 days in minutes), `trustPolicy: no-downgrade` with `trustPolicyExclude`, `blockExoticSubdeps: false`, `allowBuilds` (esbuild, the pinned prime-agent tarball, zeromq, toolchain packages; explicit `false` for `@google/genai`, koffi, protobufjs), `publicHoistPattern`, and dependency `overrides`. |
| `package.json` (root) | `packageManager: pnpm@11.15.1`, `engines.node >=22.12.0`, workspace scripts (`check`, `build:web:release`, `release:pack`, `test:web`, …), root toolchain devDependencies (Biome 2.5.5, esbuild 0.28.1, TypeScript 7, tsx, husky). |
| `biome.json` | Formatter (tabs, indent width 3, line width 120) and linter rules with the team's documented relaxations (`noExplicitAny` off, `noNonNullAssertion` off, …) and file includes. |
| `doctor.config.jsonc` | React Doctor (lint/a11y/architecture scanner) waivers: excluded files and per-rule overrides, each with a dated rationale comment. |
| `packages/fleet-prime/package.json` | Published package metadata: bins (`fleet-agent`, `fleet-prime`), `engines.node >=22.12.0`, `publishConfig.access: public`, and the pinned tarball dependencies. |

## User-state files

All under the agent directory `~/.prime/agent/` (resolved via prime-agent's `getAgentDir()`):

| Path | What it is |
| --- | --- |
| `~/.prime/agent/fleet-projects.json` | Fleet's project registry (`web/server/src/project-registry.ts`): `{ version: 1, projects: [...], sessionAssignments }`; written through a serialized atomic temp+rename chain; the launch directory is auto-registered on first load. |
| `~/.prime/agent/models.json` | Custom provider store (base URLs, API families, model id lists, env var names) read/written by `web/server/src/custom-provider-store.ts` through the provider handlers. |
| `~/.prime/agent/settings.json`, `~/.prime/agent/auth.json` | Pi settings (read/written by `SettingsManager` behind `getPrimeConfig()`; the `GET`/`PATCH /api/chat/settings` handlers) and provider credentials (`AuthStorage`; `POST`/`DELETE /api/chat/providers`). |
| `~/.prime/agent/sessions/<sessionId>.jsonl` | Session transcripts. Written only by the daemon; Fleet never appends to them. |
| `~/.prime/agent/session-artifacts/<sessionId>/presentation.json` | The [session presentation](primitives--session-presentation) sidecar (`web/server/src/prime-agent-presentation.ts`); atomic temp+rename, Zod-validated on load and write. |
| `~/.prime/agent/session-plan-presentations/<sessionId>/presentations.json` | Durable `ChatPlanPresentation` records (`web/server/src/managed-plan-presentations.ts`); deleted on `compaction_end`, rewritten on fork. |
| `~/.prime/agent/session-attachments/<sessionId>/` | Managed upload attachments (`web/server/src/managed-attachments.ts`): one `<uuid>.json` metadata file plus its data file per upload; 25 MiB per file, 100 MiB per turn. |
| `$TMPDIR/prime-agent-<UID>/daemon.sock` | The daemon socket (documented in `docs/guides/web-interface.md`); Fleet probes, and if needed spawns, the pinned daemon here. |

## Runtime toggles

- **Launcher flags** (`packages/fleet-prime/dist/web/launcher.mjs`): `--host <loopback>` (default `127.0.0.1`; accepts only `127.0.0.1`, `localhost`, `::1`), `--port <0-65535>` (default `3000`; `0` picks an ephemeral port), `--help`. Non-loopback hosts, or requests with non-loopback `Host`/`Origin` headers, are rejected. The `fleet-prime agent ...` form of the bin bypasses the web UI and runs the upstream CLI directly.
- **Tarball verification**: `PRIME_RUNTIME_VERIFY_TARBALL=1` (used by the CircleCI release job) turns the manifest cross-check into a real download-and-hash verification.
- **Keybinding surface**: panel keybindings are user-configurable, never hardcoded — `web/app/src/lib/pi/panel-keybindings.ts` defines `FleetPanelKeybindingAction` (`toggleResources`, `toggleWorkspace`, `toggleArtifacts`, `closePanel`, `focusPanel`, `focusChat`) with `DEFAULT_FLEET_PANEL_KEYBINDINGS`, overridden per browser from localStorage under `fleet-prime:v1:panel-keybindings`.
- **OpenUI prompt state**: per-session toggles (`openUI`, `openUIArtifact`, plan mode) select the appended system prompt; because the daemon fixes prompts at worker creation, the bridge reopens the session at safe boundaries (`web/server/src/daemon-runtime.ts`, `web/server/src/prime-bridge.ts`).
