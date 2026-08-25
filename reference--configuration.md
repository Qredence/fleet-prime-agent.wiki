# Configuration

Fleet Prime Agent has two configuration worlds that mirror the two halves of
the repo: engine configuration owned by `packages/coding-agent` (vendored,
upstream-defined), and fleet configuration owned by `web/server` plus root
tooling files. Engine files under `packages/` are never edited locally — see
the [UPSTREAM manifest](#upstream-manifest) below.

## Engine settings (SettingsManager)

Defined in `packages/coding-agent/src/core/settings-manager.ts` (~1,300
lines). Plain JSON, no schema library — the `Settings` interface is
TypeScript-only.

### Storage locations and precedence

| File | Scope | Path |
| --- | --- | --- |
| Global | all sessions of a user | `<agentDir>/settings.json`, where `agentDir = $PRIME_AGENT_CODING_AGENT_DIR` or `~/.prime/agent/` (`packages/coding-agent/src/config.ts` derives both from the `piConfig` block of `packages/coding-agent/package.json`: name `prime-agent`, configDir `.prime/agent`) |
| Project | one workspace | `<cwd>/.prime/agent/settings.json` (`CONFIG_DIR_NAME` joined with the session cwd) |

Effective settings are computed by `deepMergeSettings(global, project)`:
project wins per key, nested objects merge recursively. On top of that sit
in-memory runtime overrides (`applyOverrides()`), which win over both files.
Writes are scoped: each scope tracks its own modified fields (including
nested keys) and persists only those back to its file, under a
`proper-lockfile` lock with atomic tmp-file rename and `0o600` permissions.
Malformed files surface as per-scope load errors instead of crashing.
Migration code upgrades legacy keys in place (`queueMode` → `steeringMode`,
`websockets` → `transport`, old `skills` object form, `retry.maxDelayMs` →
`retry.provider.maxRetryDelayMs`, boolean `telemetry` → object).

### Selected fields of `Settings`

The interface has ~45 optional fields; the ones most often needed:

| Field | Type / default | Notes |
| --- | --- | --- |
| `defaultProvider`, `defaultModel` | string | startup model choice |
| `defaultThinkingLevel` | `"off" \| "minimal" \| "low" \| "medium" \| "high" \| "xhigh" \| "max"` | |
| `defaultServiceTier` | `ServiceTier` | provider tier |
| `recentModels` | string[] (max 20) | `"provider/id"` keys, MRU order |
| `rlmMaxDepth` | number | default RLM depth for new sessions; env `RLM_MAX_DEPTH` fills the gap; hard default 1 |
| `idleEvictionMinutes` | number \| `"off"` | daemon policy, default 90 |
| `transport` | `"auto" \| "sse" \| "websocket"` | provider transport |
| `steeringMode`, `followUpMode` | `"all" \| "one-at-a-time"` | prompt delivery |
| `compaction` | `{enabled=true, reserveTokens=16384, keepRecentTokens=20000, agentCallable=true}` | context compaction |
| `autoRefine` | `{enabled=true, turnInterval=25, compact=true, cooldownMs=20min}` | |
| `branchSummary` | `{reserveTokens=16384, skipPrompt=false}` | |
| `retry` | `{enabled=true, maxRetries=3, baseDelayMs=2000, provider:{timeoutMs,maxRetries,maxRetryDelayMs=60000}}` | exponential backoff 2s/4s/8s |
| `mcpServers` | `Record<string, McpServerConfig>` | user-declared stdio/http servers; built-ins live in the pi-ai catalog |
| `packages`, `extensions`, `skills`, `prompts`, `themes` | string arrays or package-source objects | resource loading |
| `enableSkillCommands` (true), `enableBuiltinSkills` (true), `bundledSkills.websearch` (true) | boolean | command/skill registration |
| `terminal` | `{showImages=true, clearOnShrink=false, showTerminalProgress=false, fullscreen=true, fullscreenMouse=true}` | TUI rendering |
| `images` | `{autoResize=true (cap 2000x2000), blockImages=false}` | |
| `thinkingBudgets` | `{minimal?, low?, medium?, high?}` | token budgets per level |
| `treeFilterMode` | default `"user-only"` | transcript tree filter |
| `sessionDir` | string | custom transcript storage dir (same format as `--session-dir`) |
| `telemetry` | `{enabled?, noticeShown?}` | analytics opt-out |
| `theme`, `markdown.codeBlockIndent`, `editorPaddingX`, `autocompleteMaxVisible`, `shellPath`, `shellCommandPrefix`, `npmCommand`, `quietStartup`, `hideThinkingBlock`, `warnings.anthropicExtraUsage`, `agentTraces.enabled`, `onboardingShown/Completed`, `enabledModels` | misc | |

Two getters consult environment first:
`getFullscreen()` honors `PI_FULLSCREEN=1/0` over the setting;
`getClearOnShrink()` honors `PI_CLEAR_ON_SHRINK=1`.

## Fleet config singleton (web/server/src/prime-config.ts)

`getPrimeConfig()` returns a process-wide `PrimeConfig` pinned on
`globalThis` (so Vite SSR module restarts do not drop caches). It owns the
configuration *seam* — not new config values:

| Member | What it provides |
| --- | --- |
| `agentDir` | `getAgentDir()` from the engine — `~/.prime/agent/` unless overridden |
| `authStorage` | `AuthStorage.create()` — credentials from `<agentDir>/auth.json` |
| `modelRegistry` | `ModelRegistry.create(authStorage)` — built-in catalog + `<agentDir>/models.json` overrides |
| `defaultSettings` / `settingsFor(cwd)` | cwd-scoped engine `SettingsManager` instances, cached per unique cwd |
| `resourceLoaderFor(cwd)` | fresh `DefaultResourceLoader` (skills, prompts, extensions, themes, agents files) per call |
| `projectRegistry` | `ProjectRegistry(agentDir, initialCwd)` — project/session registry state |
| `setDefaultCwd(cwd)` | rebinds the process-wide workspace ("Open project folder") |
| `reloadAuth()` | forces AuthStorage/ModelRegistry reload after credential POST/DELETE |

Initial cwd comes from `resolveDefaultWorkspaceRoot(process.cwd())`
(`web/server/src/workspace-root.ts`), preferring the git repo root over the
Vite package cwd. Per-session everything else lives in the bridge singleton
(`web/server/src/prime-bridge.ts`, exported via `web/server/src/singleton.ts`).

## Environment variables

Verified by grepping `process.env` / `import.meta.env` across
`web/app`, `web/server`, `packages/coding-agent/src` entry points, and the
engine's key-resolution code. Only variables actually read appear here.

### Provider API keys

Resolved by `packages/ai/src/env-api-keys.ts` (`getApiKeyEnvVars`); the web
Settings UI mirrors the same map in `web/server/src/prime-provider-env-map.ts`
(`PRIME_PROVIDER_ENV_MAP`) to label input fields. Special cases first:
github-copilot reads `COPILOT_GITHUB_TOKEN`, `GH_TOKEN`, `GITHUB_TOKEN`;
anthropic reads `ANTHROPIC_OAUTH_TOKEN` before `ANTHROPIC_API_KEY`.

| Provider id | Env var |
| --- | --- |
| openai | `OPENAI_API_KEY` |
| azure-openai-responses | `AZURE_OPENAI_API_KEY` |
| prime-inference | `PRIME_API_KEY` |
| deepseek | `DEEPSEEK_API_KEY` |
| google | `GEMINI_API_KEY` |
| google-vertex | `GOOGLE_CLOUD_API_KEY` (+ ADC via `GOOGLE_APPLICATION_CREDENTIALS`; project/location from `GOOGLE_CLOUD_PROJECT` / `GCLOUD_PROJECT`, `GOOGLE_CLOUD_LOCATION` — read in `packages/coding-agent/src/core/auth-storage.ts`) |
| groq | `GROQ_API_KEY` |
| cerebras | `CEREBRAS_API_KEY` |
| xai | `XAI_API_KEY` |
| openrouter | `OPENROUTER_API_KEY` |
| vercel-ai-gateway | `AI_GATEWAY_API_KEY` |
| zai | `ZAI_API_KEY` |
| mistral | `MISTRAL_API_KEY` |
| minimax / minimax-cn | `MINIMAX_API_KEY` / `MINIMAX_CN_API_KEY` |
| moonshotai / moonshotai-cn | `MOONSHOT_API_KEY` |
| huggingface | `HF_TOKEN` |
| fireworks | `FIREWORKS_API_KEY` |
| opencode / opencode-go | `OPENCODE_API_KEY` |
| kimi-coding | `KIMI_API_KEY` |
| cloudflare-workers-ai / cloudflare-ai-gateway | `CLOUDFLARE_API_KEY` |
| xiaomi + token-plan variants | `XIAOMI_API_KEY`, `XIAOMI_TOKEN_PLAN_CN_API_KEY`, `XIAOMI_TOKEN_PLAN_AMS_API_KEY`, `XIAOMI_TOKEN_PLAN_SGP_API_KEY` |
| amazon-bedrock | `AWS_PROFILE`, `AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY`/`AWS_SESSION_TOKEN`, `AWS_BEARER_TOKEN_BEDROCK`, `AWS_CONTAINER_CREDENTIALS_RELATIVE_URI`/`AWS_CONTAINER_CREDENTIALS_FULL_URI`, `AWS_WEB_IDENTITY_TOKEN_FILE` (`packages/coding-agent/src/core/auth-storage.ts`) |

### Engine behavior (`packages/coding-agent/src`)

| Variable | Read at | Effect |
| --- | --- | --- |
| `PRIME_AGENT_CODING_AGENT_DIR` | `config.ts` (`ENV_AGENT_DIR`) | relocates the whole agent dir (settings, auth, models, logs) |
| `PRIME_AGENT_SESSION_DIR`, legacy `PRIME_AGENT_CODING_AGENT_SESSION_DIR` | `config.ts` (`ENV_SESSION_DIR` / `ENV_LEGACY_SESSION_DIR`) | relocates transcript storage; checked before `settings.sessionDir` only as an override of the default dir (CLI flag > env > settings) |
| `RLM_DEPTH` | `core/session-manager.ts`, `core/agent-session.ts` | root RLM depth for new sessions (non-negative integer) |
| `RLM_MAX_DEPTH` | `core/agent-session.ts` | fallback when `settings.rlmMaxDepth` unset |
| `PRIME_AGENT_KERNEL_PYTHON`, `PRIME_AGENT_KERNEL_VENV` | `core/kernel/bootstrap.ts` | pin the kernel interpreter / venv location |
| `PRIME_AGENT_MAX_CONCURRENT_KERNEL_BOOTS` | `core/kernel/boot-gate.ts` | concurrency cap on parallel boot |
| `PRIME_AGENT_KERNEL_FORKSERVER` | `core/kernel/fork-server.ts` | set `0` to disable the fork server |
| `PRIME_AGENT_INSTALL_UV` | `core/kernel/bootstrap.ts`, `postinstall.ts` | `1` auto-installs uv, `0` forbids it |
| `PRIME_AGENT_BOOTSTRAP_KERNEL_ON_INSTALL`, `PRIME_AGENT_BOOTSTRAP_TOOLS_ON_INSTALL` | `postinstall.ts` | run kernel/tools bootstrap during npm install |
| `PRIME_AGENT_TELEMETRY`, `PRIME_AGENT_TELEMETRY_ENDPOINT`, `DO_NOT_TRACK`, `PI_OFFLINE` | `core/telemetry.ts` | telemetry on/off switch chain and endpoint override (default `https://api.primeintellect.ai/api/v1/agent-analytics/events`) |
| `PRIME_AGENT_DOWNLOAD_BASE_URL` | `utils/version-check.ts` | update-channel base URL (default: public R2 bucket) |
| `PRIME_AGENT_INTERNAL_LEGACY_OWNED_WORKER_FRONTEND` | `cli/owned-session-worker.ts` | `1` forces the legacy worker frontend |
| `HERDR_SOCKET_PATH`, `HERDR_PANE_ID`, `HERDR_ENV` | `core/extensions/builtin/herdr-agent-state.ts` | enables the Herdr integration extension |
| `PI_PACKAGE_DIR` | `config.ts` | overrides package dir resolution (Nix/Guix stores) |
| `PI_SHARE_VIEWER_URL` | `config.ts` | share-viewer base (default `https://pi.dev/session/`) |
| `PI_SKIP_VERSION_CHECK`, `PI_OFFLINE` | `main.ts`, `utils/version-check.ts` | skip update check / force offline mode |
| `PI_STARTUP_BENCHMARK` | `main.ts`, `cli/daemon-launch.ts` | startup timing instrumentation |
| `PI_TIMING` | `core/timings.ts` | `1` enables internal timing log |
| `PI_CLEAR_ON_SHRINK`, `PI_FULLSCREEN` | `core/settings-manager.ts` | terminal fallbacks (see above) |
| `VISUAL`, `EDITOR`, `TMUX`, `TERM`, `TERM_PROGRAM`, `COLORTERM`, `WT_SESSION`, `DISPLAY`, `WAYLAND_DISPLAY`, `TERMUX_VERSION`, `HOME`, `PATH`, `NODE_ENV` | various (`modes/interactive/*`, `utils/clipboard*`, theme detection) | ambient terminal/editor/platform detection |

### Fleet surfaces

| Variable | Read at | Effect |
| --- | --- | --- |
| `VITE_FLEET_PI_CHAT_RUNTIME_URL` | `web/app/src/lib/pi/chat-runtime-url.ts` | build-time browser override: prefixes `/api/health`, `/api/chat`, `/api/projects`, `/api/workspace` requests with this base URL so the UI can target a remote runtime. Empty/unset keeps same-origin. Non-API paths stay local (see tests in `chat-runtime-url.test.ts`); documented in `web/app/ARCHITECTURE.md`. |
| `PRIME_BRIDGE_DEBUG` | `web/server/src/prime-bridge.ts`, `handlers/chat.ts` | `1` enables verbose bridge/handler debug logging |

`web/app/src` contains no direct `process.env.*` reads — the browser side is
Vite-env only.

## Tooling configs (repo root)

| File | Contents |
| --- | --- |
| `.npmrc` | Single setting: `min-release-age=7`. Supply-chain cooldown — version resolution never picks releases younger than 7 days; locked versions and `npm ci` are unaffected. Needs npm >= 11.10 to enforce. Emergency override: `npm install --min-release-age=0 <pkg>`. See [Dependencies](reference--dependencies#freshness-policy). |
| `biome.json` | Biome 2.5.5. Formatter: tabs, width 3, line width 120. Linter preset `recommended` with targeted relaxations (`noExplicitAny` off, `noNonNullAssertion` off, `useOptionalChain` off, etc.). `files.includes` scopes checks to `packages/*/src|test` and `web/*/src` TypeScript, excluding generated files (`models.generated.ts`, `routeTree.gen.ts`). |
| `tsconfig.base.json` | ES2022 target, Node16 module/resolution, strict mode, declaration + maps, decorators on. |
| `tsconfig.json` | Extends base; adds path mappings aliasing `@earendil-works/pi-*` straight into vendored sources (`packages/*/src/index.ts`), includes only `packages/{ai,agent,tui,coding-agent}` src/test/examples. Web packages typecheck separately (`pnpm --dir web run typecheck`). `npm run check` typechecks via `tsgo --noEmit` (typescript 7 native preview at repo root; web uses typescript 6.x). |
| `doctor.config.jsonc` | react-doctor scan config for `web/`: ignore globs plus ~30 documented waivers keyed by rule (`react-doctor/*`, `deslop/*`), each citing the reason (library-by-design, false positive with evidence, reserved future UI). Waivers dated 2026-08-11. |
| `skills-lock.json` | Lockfile for repo-level skills fetched from GitHub (8 assistant-ui skill pages + beui): source repo, skill path, content hash per entry. |
| `.github/dependabot.yml` | Weekly schedule with `cooldown.default-days: 7` matching `.npmrc`; `open-pull-requests-limit: 0` entries disable dependency PRs into vendored `packages/*` dirs; root ignores list engine-managed deps (`@anthropic-ai/sdk`, `@google/genai`, `@mistralai/mistralai`, `chalk`, `esbuild`). Security-advisory PRs bypass cooldown by design. |

## UPSTREAM manifest

Root file `UPSTREAM` pins the vendored engine verbatim:

| Field | Value | Meaning |
| --- | --- | --- |
| `repo` / `repoUrl` | `PrimeIntellect-ai/prime-agent` (+ https URL) | upstream source |
| `tag` | `v0.8.0` | pinned release |
| `sha` | `8d7deeab5861bf9d77bde3d8511046a5c799818d` | exact commit verified by `node scripts/sync-upstream.mjs --verify` (first step of `npm run check`) |
| `vendoredPaths` | `packages/ai`, `packages/agent`, `packages/tui`, `packages/coding-agent`, `prime-agent-runtime` | directories replaced wholesale by `--apply <tag>` |
| `generatedPaths` | `packages/ai/src/models.generated.ts` | excluded from drift verification |

Related constants worth knowing when a sync lands: the daemon protocol is
versioned inside the engine (`DAEMON_PROTOCOL_VERSION = 7`,
`DAEMON_SCHEMA_REVISION = 22`,
`DAEMON_SCHEMA_ID = "protocol-7-schema-22-4d515169dc6b"` in
`packages/coding-agent/src/modes/daemon/daemon-protocol.ts`); when either
constant moves, review `web/docs/architecture/fleet-adapter-contract-v1.md`
and update `web/server` in the same PR.
