# Providers and models

Active contributors: Zachary BENSALEM

Fleet manages LLM providers and models through the web UI, writing through to
the pinned Prime Agent engine's configuration. Credentials are stored in the
engine's auth storage, custom providers are registered in the engine's
`models.json`, and the model list comes from the engine's `ModelRegistry`. This
page covers the provider catalog, credential endpoints, OAuth login, model
listing and discovery, and the composer's model selector.

## Purpose

The engine resolves models from providers at turn time; Fleet's job is to let
users configure that surface without touching JSON files by hand:

- Show which providers are configured, which env var each one looks for, and
  whether OAuth is available.
- Accept pasted API keys for builtin providers and full registrations (base URL
  + api family + model ids) for custom providers.
- Run interactive OAuth logins (device-code or redirect-callback style) for
  providers like GitHub Copilot.
- List models (filtered by auth and enabled-model patterns), discover models
  from OpenAI-compatible endpoints, and apply model/thinking-level choices to
  live sessions.

Credential secrets never appear in API responses: the server reports only
`isConfigured` booleans and env-var hints. See [Security](security) for
the broader secret-handling policy.

## How it works

### Provider catalog

`web/protocol/src/provider-catalog.ts` is the shared, browser-safe source of
truth for provider identity:

- `PI_PROVIDER_CATALOG` is the user-facing credential surface: id, display
  name, and the single env var used for detection (`OPENAI_API_KEY`,
  `ANTHROPIC_API_KEY`, `GEMINI_API_KEY`, ...). It is intentionally a subset of
  the engine's full provider list, `PI_LLM_RUNTIME_PROVIDER_IDS`, which mirrors
  pi-ai's env map and is kept in sync by a catalog integrity test.
- `authType: "oauth"` marks OAuth-only providers (`github-copilot`), which are
  excluded from the key-paste UI (`CREDENTIAL_UI_PROVIDERS`).
- `INFRA_PROVIDER_IDS` (daytona, daytona-target, OCC base-url/model companions)
  are config entries, not selectable LLMs.
- Provider id families: `openai-chat-completions` is the reserved default
  OpenAI-compatible slot; named instances get
  `openai-chat-completions+<slug>` (`isOccProviderId`); general custom
  providers get `custom+<slug>` (`isCustomProviderId`). `allocateProviderId`
  appends `-2`, `-3`, ... then a timestamp suffix to find a free id, and
  `toInstanceSlug` normalizes display names (lowercase, accent-stripped,
  hyphenated, 48 chars).
- `PiCustomProviderApi` names the four engine api families for custom
  providers: `openai-completions`, `openai-responses`, `anthropic-messages`,
  `google-genai`. `isOccFamilyApi` picks the two OpenAI-compatible ones, which
  is what model discovery supports.
- `PROVIDER_ENV_SCRUB_VAR_NAMES` lists every provider env var scrubbed from
  remote (Vercel) runtimes so org keys never reach chat or tools.

### Provider endpoints

`web/server/src/handlers/chat-providers.ts` serves Settings → Providers:

- `GET /api/chat/providers` — builds one `ChatProviderInfo` row per provider
  id (builtin ids from the engine's `getProviders()`, plus every
  `models.json` custom entry, plus the always-offered default OCC slot). Each
  row carries `isConfigured` from `ModelRegistry.getProviderAuthStatus`, an
  env-var hint (builtin: from the mirrored `PRIME_PROVIDER_ENV_MAP` plus two
  extra hints for anthropic and bedrock; custom: the recorded env var name),
  and for OCC/custom rows the api family, base URL, display name, model ids,
  and a `discoverable` flag. No secret values are included.
- `POST /api/chat/providers` — two paths. Plain catalog providers store the key
  in `AuthStorage` (`{ type: "api_key", key }`) and reload auth. Managed
  providers (`custom+*`, OCC ids, `providerId: "custom"`, or
  `createOccInstance: true`) are validated (http(s) base URL required, api
  family must be one of the four, at least one model id for instances),
  registered through `upsertCustomProvider` into
  `~/.prime/agent/models.json`, then the key is stored under the final provider
  id. Creating a new instance requires `displayName`.
- `DELETE /api/chat/providers` — removes the auth entry, and for managed ids
  also deletes the `models.json` registration (the default OCC slot keeps a
  synthesized row afterwards).

Every mutation responds with the full refreshed provider list, so the UI just
replaces its cache.

### Custom provider store

`web/server/src/custom-provider-store.ts` owns the `models.json` writes:

- Entries follow the engine's `ModelsConfig.providers[id]` shape. Fields the
  UI does not manage (`compat`, `modelOverrides`, `headers`, model-level
  extras) are preserved verbatim on upsert; model lists merge by id with
  incoming fields winning.
- `apiKey` in `models.json` is an **env-var reference**, not a secret:
  `envVarNameForManagedProvider` derives names like
  `OPENAI_CHAT_COMPLETIONS_API_KEY`, `OPENAI_CHAT_COMPLETIONS_<SLUG>_API_KEY`,
  or `CUSTOM_<SLUG>_API_KEY`; the actual key lives in the engine's auth
  storage (`~/.prime/agent/auth.json`) keyed by provider id.
- Api family mapping: the Settings value `google-genai` is stored as
  `google-generative-ai` (`storedApiForCustomProvider`) and mapped back on
  read (`uiApiForCustomProvider`). Other families round-trip unchanged.
- Writes are atomic (temp file + rename), the directory is created mode 0700,
  and a corrupt existing `models.json` aborts the update rather than being
  overwritten (reads tolerate `//` comments and trailing commas).
- `isDiscoverableEntry` gates model discovery: only entries with an http(s)
  base URL and no api family, or an OCC-family api family, qualify.

### OAuth login flow

`web/server/src/handlers/chat-providers-oauth.ts` exposes
`POST /api/chat/providers/oauth` as a stateful device-code-style state machine
in one endpoint. The request body decides the transition:

| Body | Action |
| --- | --- |
| `{ providerId }` | `startOAuthLogin` — validate against the engine's OAuth providers, create a login session, kick off `AuthStorage.login` |
| `{ loginId }` | poll the current status snapshot |
| `{ loginId, promptAnswer }` | continue — feed the answer into the pending prompt (e.g. pasted redirect URL) |
| `{ cancel: true, loginId }` | abort the controller and drop the session |

Server-side, `startOAuthLogin` runs the engine login with callbacks:
`onAuth` records `authUrl` + `instructions` and extracts the user code with
`extractOAuthUserCode` (regex `Enter code:\s*([A-Za-z0-9-]+)`); `onPrompt` and
`onManualCodeInput` park the login in `waiting` with a `prompt` describing what
to paste and suspend on a promise until `continueOAuthLogin` resolves it.
Completion reloads auth and the response's `success` status carries the
refreshed provider list. Logins expire after 16 minutes
(`LOGIN_TTL_MS`); login sessions are module-level state and do not survive HMR.

```mermaid
sequenceDiagram
    participant UI as Settings dialog
    participant API as POST /api/chat/providers/oauth
    participant Engine as AuthStorage.login (pi-ai oauth)

    UI->>API: { providerId: "github-copilot" }
    API->>Engine: login(providerId, callbacks)
    Engine-->>API: onAuth { url, instructions }
    API-->>UI: { status: "waiting", loginId, authUrl, userCode }
    loop every 1.5s
        UI->>API: { loginId } (poll)
        API-->>UI: snapshot
    end
    opt prompt for redirect URL
        UI->>API: { loginId, promptAnswer: "http://localhost:...?code=..." }
    end
    Engine-->>API: login promise resolves
    API-->>UI: { status: "success", providers: [...] }
```

The client loop lives in
`web/design/src/components/fleet-pi/pi/config-panel/sections/use-oauth-login-flow.ts`
(poll interval 1.5s, cancellation on unmount, generation counters to discard
stale results).

### Model listing

`GET /api/chat/models` (`web/server/src/handlers/chat-models.ts`) reads
`ModelRegistry.getAll()` from the engine and projects each model into
`ChatModelInfo`:

- `key` is `provider/id`; `available` reflects configured auth
  (`hasConfiguredAuth`).
- Thinking levels come from the engine's `getSupportedThinkingLevels`; the
  default level is `medium` for reasoning models and `off` otherwise, clamped
  to the supported set.
- `scope=enabled` (the default) filters to models with configured auth and,
  when the cwd's settings define `enabledModels`, to models matching those
  patterns; `scope=all` returns the full registry for Settings model curation.
- Enabled-model patterns (`web/protocol/src/model-patterns.ts`) are glob
  matches against id/name/key/`provider/id` forms, case-insensitive, with a
  trailing `:<level>` thinking suffix stripped. `undefined` allows all models,
  `[]` denies all. Glob regexes are cached (cap 500).
- The response also returns `selectedModelKey`, `defaultProvider`,
  `defaultModel`, and `defaultThinkingLevel` from the cwd-scoped settings, so
  the composer can restore the saved selection. Model defaults are edited via
  `PATCH /api/chat/settings` (see
  [Web API](api--web-api)).

Model resolution is cwd-scoped: the handler resolves the request's
`projectId` to a canonical directory and uses `settingsFor(cwd)`.

### OCC model discovery

`POST /api/chat/models/discover`
(`web/server/src/handlers/chat-models-discover.ts`) probes a custom provider's
OpenAI-compatible `/v1/models` endpoint:

1. Look up the stored API key via `ModelRegistry.getApiKeyForProvider`; no key
   means an empty result, not an error.
2. Only OCC-family entries with an http(s) base URL qualify; anything else
   returns empty.
3. `openAiModelsUrl` appends `/v1/models` (or just `/models` when the base URL
   already ends in `/v1`), strips query/hash, and the server fetches it with
   `Authorization: Bearer <key>` and a 10s timeout.
4. Discovered ids are returned as minimal `ChatModelInfo` rows
   (`reasoning: false`, input text only, thinking `off`) and appended to the
   provider's `models.json` entry via `addCustomProviderModelIds`, preserving
   existing model definitions.

Discovery failures (network, non-200, bad JSON) all degrade to an empty
`models` list.

### Applying model and thinking level

- `POST /api/chat/model` (`handlers/chat-model.ts`) calls
  `PrimeBridge.setModel`, which validates the pair against the registry
  ("Unknown model" otherwise) and forwards to the session connection.
- Turn requests can carry a `model` selection too: `handleChatPost` applies
  `setModel` and, when the selection includes a `thinkingLevel`,
  `connection.setThinkingLevel` before firing the prompt. `PrimeBridge` also
  exposes a session-wide `setThinkingLevel` fan-out across live sessions.
- Thinking levels on the wire are the seven-value `ChatThinkingLevel` union:
  `off`, `minimal`, `low`, `medium`, `high`, `xhigh`, `max`
  (`web/protocol/src/chat-protocol.ts`). The design package maps them to labels
  and clamps selections to what a model supports
  (`availableThinkingLevels`/`clampThinkingLevel` in
  `web/design/src/lib/pi/chat-helpers.ts`).
- Forks carry the source model/thinking level/service tier over explicitly
  (skipping the engine's `unknown/unknown` placeholder model), so a forked
  session does not silently fall back to defaults.
- Error frames from turns pass through `withOAuthBindingGuidance` in
  `web/server/src/event-mapper.ts`: messages matching
  `Stored OAuth credentials are not bound to <url>; re-run /mcp login <name>`
  are rewritten into actionable guidance (the 0.8.0 runtime made MCP OAuth
  credentials endpoint-bound, so pre-upgrade logins need one re-login).

### Model selector UX

The composer's model picker is
`web/design/src/components/elements/model-selector.tsx`:

- A combobox popover that groups models by provider, searches across
  id/name/provider/keywords, marks unavailable models, and shows a reasoning
  effort slider (over the model's `efforts`) when the selected model is a
  reasoning model.
- It is mounted as the leading action of the input bar
  (`web/design/src/components/fleet-pi/chat/fleet-pi-input-bar.tsx`), next to
  the mode selector, with the effort shown inline in the trigger on wide
  layouts.
- Model options come from `GET /api/chat/models` (enabled scope) via
  `useChatModels`/`useChatModelCatalog` in `web/app/src/lib/pi/chat-queries.ts`;
  the Settings dialog additionally gets the `scope=all` catalog plus model
  discovery for OCC providers.
- Selection state is held in `useChatShellState` (`modelKey`,
  `thinkingLevel`, `modelSelection`) and sent along with turns by `usePiChat`.

Settings → Providers UI (`provider-credentials-section.tsx`,
`provider-credentials-list.tsx`, `provider-credentials-editor.tsx`,
`provider-oauth-sign-in.tsx` in
`web/design/src/components/fleet-pi/pi/config-panel/sections/`) consumes the
`ChatProviderInfo` rows: configured providers with remove/update actions, an
add-provider picker over unconfigured catalog entries, key paste with env-var
hints, and the OAuth sign-in panel driven by the flow above.

## Key source files

| File | Role |
| --- | --- |
| `web/protocol/src/provider-catalog.ts` | Catalog, id families, slugs, env scrub lists |
| `web/protocol/src/model-patterns.ts` | Glob/exact enabled-model pattern matching |
| `web/protocol/src/chat-protocol.ts` | `ChatProviderInfo`, `ChatModelInfo`, OAuth request/response, `ChatThinkingLevel` |
| `web/server/src/handlers/chat-providers.ts` | List/update/remove providers |
| `web/server/src/handlers/chat-providers-oauth.ts` | OAuth login state machine |
| `web/server/src/handlers/chat-models.ts` | Model listing with scope + patterns |
| `web/server/src/handlers/chat-models-discover.ts` | OCC `/v1/models` discovery probe |
| `web/server/src/handlers/chat-model.ts` | Per-session model switch |
| `web/server/src/custom-provider-store.ts` | `models.json` reads/writes, env-var references, api mapping |
| `web/server/src/prime-provider-env-map.ts` | Mirror of pi-ai's provider env map |
| `web/server/src/prime-config.ts` | `AuthStorage`/`ModelRegistry` singletons, `reloadAuth` |
| `web/server/src/event-mapper.ts` | `withOAuthBindingGuidance` on error frames |
| `web/design/src/components/elements/model-selector.tsx` | Composer model/effort picker |
| `web/design/src/components/fleet-pi/pi/config-panel/sections/` | Settings provider UI + OAuth flow hook |
| `web/app/src/lib/pi/chat-queries.ts` | React Query wrappers for model/provider endpoints |

## Edge cases and gaps

- `GET /api/chat/providers` always synthesizes the default
  `openai-chat-completions` row even with no `models.json` entry, so the "add
  named instance" flow stays visible; removing the default slot's registration
  leaves that synthesized row behind.
- The model discovery probe sends the stored key as a bearer token to the
  user-configured base URL; a base URL pointed at a malicious host would
  receive the key. The server only does this for explicit user-configured
  providers.
- OAuth login sessions are process-local and expire after 16 minutes; an HMR
  restart of the dev server drops in-flight logins (polling then reports
  "Unknown or expired OAuth login").
- Discovered models are registered as text-only, non-reasoning, thinking `off`
  stubs; richer capabilities must be added to `models.json` manually.
- `enabledModels` patterns come from cwd-scoped engine settings, so different
  projects can offer different model subsets even with identical credentials.
- The `google-genai` ↔ `google-generative-ai` mapping exists only in the
  custom-provider store; builtin Google providers use engine naming directly.

## Related pages

- [Web API](api--web-api) — endpoint reference
- [Web protocol](packages--web-protocol) — contract types
- [PrimeBridge](packages--web-server--prime-bridge) — where `setModel` lands
- [Streaming chat](features--streaming-chat) — model selection in turn requests
- [Security](security) — credential storage and scrubbing
