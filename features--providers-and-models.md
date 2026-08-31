# Providers and models

## Active contributors

- Zachary BENSALEM

## User story

You open Settings, paste an OpenAI key, add a self-hosted OpenAI-compatible endpoint with a name and a base URL, discover its models, and pick one as the default. Fleet stores the credential in the engine's `auth.json`, registers the endpoint in the engine's `models.json`, and the new models show up in the composer's model picker for every session in the project.

## How it works

### The provider list

`GET /api/chat/providers` (`web/server/src/handlers/chat-providers.ts`) is fully engine-driven: it unions the built-in providers reported by pi-ai's `getProviders()` with the custom providers defined in `~/.prime/agent/models.json`, and always offers the generic OpenAI Chat Completions slot. Display names come from a built-in table plus [the provider catalog](packages--web-protocol) (`web/protocol/src/provider-catalog.ts`); `isConfigured` comes from the engine's `ModelRegistry.getProviderAuthStatus`. The env-var hint shown next to a credential field (`OPENAI_API_KEY`, `GEMINI_API_KEY`, …) is mirrored in `web/server/src/prime-provider-env-map.ts` — an inlined copy of pi-ai's private `envMap`, extended with special cases for `ANTHROPIC_API_KEY` and Bedrock's bearer token.

The catalog separates three concerns:

- `PI_PROVIDER_CATALOG` — the user-facing credential surface (16 entries) with each provider's detection env var; `github-copilot` is OAuth-only.
- `INFRA_PROVIDER_IDS` — providers that are infrastructure rather than selectable LLMs (Daytona sandbox, the OpenAI-compatible base-URL/model companion entries); excluded from credential UI and model scrubbing.
- `PI_LLM_RUNTIME_PROVIDER_IDS` and `PROVIDER_ENV_SCRUB_VAR_NAMES` — the full engine provider list and the env vars scrubbed on Vercel so org credentials never reach chat or bash. A catalog integrity test fails if these drift from the engine.

### Custom providers beyond the catalog

Any OpenAI/Anthropic/Google-compatible endpoint can be registered through two id families: named OpenAI Chat Completions instances (`openai-chat-completions+<slug>`) and general custom providers (`custom+<slug>`). Display names are normalized by `toInstanceSlug` (lowercase, accent-free, ≤ 48 chars), and `allocateProviderId` appends `-2`, `-3`, … then a timestamp suffix on collision. Saving calls `POST /api/chat/providers`, which:

1. Upserts the provider into `models.json` via `web/server/src/custom-provider-store.ts` — preserving fields the UI does not manage (`compat`, `modelOverrides`, `headers`), mapping the UI's `google-genai` API family to the engine's `google-generative-ai`, and storing the **env-var name** (derived by `envVarNameForManagedProvider`, e.g. `CUSTOM_NEBIUS_API_KEY`) in `apiKey` while the secret itself goes to `auth.json`.
2. Stores the credential with `AuthStorage.set` and reloads auth + `ModelRegistry` so the change applies to active sessions.

`DELETE /api/chat/providers` removes the `models.json` entry and the credential together. OAuth providers (GitHub Copilot) instead use `POST /api/chat/providers/oauth` for a browser login flow.

### Model listing and patterns

`GET /api/chat/models` returns `ModelRegistry.getAll()`; scope `enabled` (the default) filters to models with configured auth and then applies the project's `enabledModels` patterns using `web/protocol/src/model-patterns.ts`: `undefined` allows all, `[]` denies all, otherwise a pattern matches case-insensitively against the model's id, `modelId`, name, key, and `provider/modelId` forms, with `*`/`?` globs and an optional trailing `:<thinking-level>` suffix that is stripped before matching. `POST /api/chat/models/discover` fetches `<baseUrl>/v1/models` from a discoverable OCC-family endpoint with the stored bearer key (10-second timeout) and merges the discovered ids into `models.json` via `addCustomProviderModelIds`.

```mermaid
graph TD
    D["Settings dialog<br/>Providers and LLM Models panes"] -->|"POST /api/chat/providers"| P["handlers/chat-providers.ts"]
    D -->|"PATCH /api/chat/settings"| S["handlers/chat-settings.ts"]
    D -->|"POST /api/chat/models/discover"| DISC["handlers/chat-models-discover.ts"]
    P -->|"credential"| A["AuthStorage (auth.json)"]
    P -->|"provider registration"| MJ["models.json<br/>custom-provider-store"]
    P --> R["AuthStorage + ModelRegistry reload"]
    DISC --> MJ
    S --> SM["SettingsManager<br/>default model + enabledModels"]
    MJ --> L["GET /api/chat/models<br/>scope=enabled + patterns"]
    SM --> L
    L --> MP["Model picker and session defaults"]
```

### Draft and commit in the settings dialog

The settings dialog (`web/design/src/components/product/fleet-pi/pi/settings-dialog.tsx`) is a 9-section registry (`settings-sections.ts`: appearance, chat, sandbox, providers, llm-models, skills, pi-harness, keybindings, sessions) over a single draft of `ChatPiSettings` with per-section commit and a discard flow. The provider panes are handled by `ProviderCredentialsSection` and its controller (`use-provider-credentials-controller.ts`): an add-picker lists unconfigured providers plus a "Custom provider" template row, an OCC pick starts a named instance, and `canSave` enforces the per-family required fields (base URL + model for OCC, display name + models for custom). Saving calls `onUpdateProvider` → `POST /api/chat/providers` and reports success as "applied to your active sessions".

The LLM Models pane (`use-model-defaults-form.ts`) merges the full catalog (`scope=all`) with discovery results filtered to configured providers; enable/disable toggles autosave new `enabledModels` patterns immediately, while the default model goes through the explicit commit flow (`commitModelSettings` → `PATCH /api/chat/settings`, which writes the engine's settings via `SettingsManager.setDefaultModelAndProvider` / `setEnabledModels`). Closing the dialog either silently commits the model draft, prompts a discard dialog, or waits while a save is in flight.

## Key modules

| Module | What it does |
| --- | --- |
| `web/protocol/src/provider-catalog.ts` | Catalog, infra/OAuth filtering, instance-id helpers (`toInstanceSlug`, `allocateProviderId`), scrub lists |
| `web/protocol/src/model-patterns.ts` | Glob/exact model-pattern matching with thinking-level suffix stripping |
| `web/server/src/handlers/chat-providers.ts` | `GET`/`POST`/`DELETE /api/chat/providers`; credential + models.json registration |
| `web/server/src/handlers/chat-models.ts` | Model listing with enabled-scope pattern filtering |
| `web/server/src/handlers/chat-models-discover.ts` | `/v1/models` discovery for OCC-family endpoints |
| `web/server/src/custom-provider-store.ts` | Read/upsert/remove custom providers in `~/.prime/agent/models.json` (atomic writes, field preservation) |
| `web/server/src/prime-provider-env-map.ts` | Mirrored env-var hints for built-in provider credential fields |
| `web/server/src/prime-config.ts` | Process-wide `AuthStorage`, `ModelRegistry`, `SettingsManager` singletons |
| `web/server/src/handlers/chat-settings.ts` | `GET`/`PATCH /api/chat/settings` onto engine settings (defaults, enabledModels, compaction, …) |
| `web/design/src/components/product/fleet-pi/pi/settings-dialog.tsx` | Dialog shell: draft core, per-section save, discard-on-close |
| `web/design/src/components/product/fleet-pi/pi/config-panel/sections/use-provider-credentials-controller.ts` | Provider editing state machine: picker, custom/OCC editors, save/remove |
| `web/design/src/components/product/fleet-pi/pi/settings/use-model-defaults-form.ts` | Model curation: discovery, pattern autosave, default-model commit, baseline/dirty tracking |

## Configuration and extension points

- Credentials per provider live in the engine's `auth.json`; custom endpoints in `models.json` — both edited through the API, never hardcoded.
- Adding an engine built-in requires updating `PRIME_PROVIDER_ENV_MAP` (or `EXTRA_BUILTIN_ENV_HINTS`), `PI_LLM_RUNTIME_PROVIDER_IDS`, and the scrub list; the catalog integrity test enforces the sync.
- `enabledModels` accepts globs (`openai/gpt-4*`) and per-pattern thinking suffixes; an empty array intentionally disables all models.
- Instance-id allocation is shared by the local file store so future store backends keep the same id scheme.

## Integration with the rest of the system

Provider credentials and model defaults are read per session by [prime-bridge](packages--web-server--prime-bridge) (`setModel` resolves through `ModelRegistry` before delegating to the connection) and per project by the cwd-scoped settings described in [settings panels](packages--web-design--panels-settings). The catalog and pattern helpers are part of [web-protocol](packages--web-protocol), shared by client and server. The full request surface is listed in [the web API](api--web-api), and related configuration knobs are indexed in [the configuration reference](reference--configuration).
