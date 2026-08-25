# Providers and models

Active contributors: Mario Zechner, Markus Ylisiurunen, Zachary BENSALEM

Provider management spans three layers: the Settings UI
(`web/design/src/components/fleet-pi/pi/config-panel`), the REST surface
(`web/app/src/routes/api/chat/providers*` delegating to
`web/server/src/handlers/chat-providers*.ts`), and the engine's credential
and model machinery (`packages/coding-agent/src/core/auth-storage.ts`,
`model-registry.ts`, catalog generated into
`packages/ai/src/models.generated.ts`). See
[providers package page](packages--ai--providers) for the engine side.

## Built-in catalog

`GET /api/chat/providers` merges three sources:

- **Engine providers**: ids reported by `getProviders()` from `packages/ai`
  (Anthropic, OpenAI, Google Gemini, Bedrock, Vertex, Groq, xAI, OpenRouter,
  and more; display names in `BUILT_IN_PROVIDER_DISPLAY_NAMES`).
- **Settings catalog**: `KNOWN_PROVIDERS` from
  `web/protocol/src/provider-catalog.ts` contributes names, env-var hints,
  and OAuth flags.
- **Custom entries**: providers registered in the engine's
  `~/.prime/agent/models.json` (see below), plus the always-present
  `openai-chat-completions` slot so the "add named instance" flow stays
  visible.

Each row is a `ChatProviderInfo`: `id`, `name`, `isConfigured` (from
`ModelRegistry.getProviderAuthStatus`), `envVarName` hint,
`authType: "apiKey" | "oauth"`, `supportsOAuth`, and — for managed rows —
`api`, `baseUrl`, `modelIds`, `discoverable`.

Env-var hints shown next to credential fields come from
`web/server/src/prime-provider-env-map.ts`, an inlined mirror of pi-ai's
private `envMap` (`OPENAI_API_KEY`, `GEMINI_API_KEY`, `HF_TOKEN`, ...), plus
two extras defined in `chat-providers.ts`: `anthropic` -> `ANTHROPIC_API_KEY`
(special-cased after `ANTHROPIC_OAUTH_TOKEN` in
`packages/ai/src/env-api-keys.ts`) and `amazon-bedrock` ->
`AWS_BEARER_TOKEN_BEDROCK`. The secret itself never lives in models.json;
only the env-var reference does.

## Custom provider add flow

The Settings Providers tab (`provider-credentials-section.tsx`) offers an add
picker with two creation paths, both handled by `POST /api/chat/providers`
(`handleChatProvidersPost`):

1. **OpenAI-compatible instance** (`createOccInstance: true`): a named
   instance of the generic Chat Completions family. The id becomes
   `openai-chat-completions+<slug>` (OCC prefix constants in
   `web/protocol/src/provider-catalog.ts`).
2. **General custom provider** (`providerId: "custom"`): any API family —
   `openai-completions`, `openai-responses`, `anthropic-messages`,
   `google-genai`. The id becomes `custom+<slug>`, and the entry is written
   through `web/server/src/custom-provider-store.ts` into models.json's
   `providers` map, preserving unknown fields (`compat`, `modelOverrides`,
   `headers`) and merging model lists by id. Writes are atomic (tmp +
   rename) and refuse to rewrite a file they cannot parse; reads tolerate
   `//` comments and trailing commas.

Both paths require a displayName (used for the slug), an http(s) `baseUrl`,
at least one model id, and an API key. The key goes to `auth.json` via
`AuthStorage.set(providerId, {type: "api_key", key})`; models.json records
the derived env-var name instead (`CUSTOM_<SLUG>_API_KEY` or
`OPENAI_CHAT_COMPLETIONS_<SLUG>_API_KEY` from `envVarNameForManagedProvider`).
The handler ends with `config.reloadAuth()` so live sessions see new
credentials.

### Model discovery probe

`POST /api/chat/models/discover`
(`web/server/src/handlers/chat-models-discover.ts`) probes a provider's base
URL: it normalizes `<baseUrl>` to end at `/v1/models` (`openAiModelsUrl`),
fetches it with `Authorization: Bearer <stored key>` and a 10 s timeout, maps
`data[].id` entries into `ChatModelInfo` rows, and on success persists the
discovered ids back into models.json via `addCustomProviderModelIds`.
Discovery is offered only when the row is `discoverable` (http(s) base URL
and an OCC-family or unset API). The Settings "Add models" dialog
(`add-models-dialog.tsx`) calls this per provider and lets the user merge
results into the enabled model set.

## Credentials: where keys actually live

All secrets resolve through `AuthStorage`
(`packages/coding-agent/src/core/auth-storage.ts`), persisted to
`~/.prime/agent/auth.json` under a file lock. Lookup priority for a request:
runtime override (CLI `--api-key`), Prime CLI config (Prime Inference),
`auth.json`, environment variables, then a fallback resolver fed by
models.json custom-provider entries. API-key values may also be stored as
`!command` references resolved on read. Fleet writes only through
`AuthStorage.set/remove`; `web/server/src/custom-provider-store.ts` never
touches key material.

## Thinking levels

Levels are the union type `ChatThinkingLevel = off | minimal | low | medium |
high | xhigh | max` in `web/protocol/src/chat-protocol.ts`. `GET /api/chat/
models` reports each model's `thinkingLevels` (from pi-ai's
`getSupportedThinkingLevels`) and a `defaultThinkingLevel` (`medium` for
reasoning models, else `off`). The composer clamps the selected level to the
active model's supported set (`availableThinkingLevels`/`clampThinkingLevel`
in `web/design/src/lib/pi/chat-helpers.ts`); `/effort <level>` resolves
locally in `web/app/src/lib/pi/slash-commands.ts`. The level rides along in
every `POST /api/chat` body as part of `model` (`ChatModelSelection`) and is
applied server-side before prompting; changes emit
`thinking_level_changed` events that become presentation frames.

## Model selection in the composer

`useChatShellState` (`web/app/src/lib/pi/use-chat-shell-state.ts`) owns
`modelKey` + thinking level state, seeded from `/api/chat/models`'
`selectedModelKey` (settings default) and falling back to the first available
model whenever the current pick loses configured auth. The selection is
converted by `toModelSelection` into `{provider, id, thinkingLevel}` and sent
with every turn; `POST /api/chat/model` can also switch mid-session. Defaults
are editable persistently under Settings > LLM Models
(`model-defaults-section.tsx`), which PATCHes `/api/chat/settings`
(`setDefaultModelAndProvider`, `setDefaultThinkingLevel`).

## Settings > Providers UI

The dialog shell (`settings-dialog.tsx`, section registry in
`settings-sections.ts`) renders the Providers tab from
`config-panel/sections/provider-credentials-section.tsx`:

- `provider-credentials-list.tsx` shows configured rows with search.
- `provider-credentials-editor.tsx` handles plain catalog credentials, the
  OCC/custom creation forms (name, API family, base URL, model ids), and the
  remove confirmation.
- `provider-oauth-sign-in.tsx` + `use-oauth-login-flow.ts` run interactive
  logins (see [OAuth](features--oauth)).

Related pages: [OAuth](features--oauth), [Slash commands](features--slash-commands)
(`/login`, `/logout`, `/model`), [streaming chat](features--streaming-chat) for how
`model` rides on the turn request, and
[ai package index](packages--ai).
