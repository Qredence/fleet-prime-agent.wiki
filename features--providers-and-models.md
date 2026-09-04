# Providers and models

Active contributors: Zachary BENSALEM

## Purpose

Fleet exposes the Prime Agent provider and model configuration through
browser-safe catalog APIs. It supports built-in credential entries, OAuth
providers, custom providers, OpenAI-compatible instances, model discovery, and
enabled-model patterns.

## Catalog and storage

`web/protocol/src/provider-catalog.ts` owns provider labels, credential
metadata, environment names, infrastructure exclusions, and instance ID
helpers. Custom providers are stored by
`web/server/src/custom-provider-store.ts`; the server maps credentials through
`web/server/src/prime-provider-env-map.ts` without returning secret values.

`web/server/src/handlers/chat-providers.ts` lists catalog/custom/OCC rows,
stores or removes credentials, and validates API selection. OAuth lifecycle
is managed by `web/server/src/handlers/chat-providers-oauth.ts`. Model listing
and discovery are implemented in
`web/server/src/handlers/chat-models.ts` and
`chat-models-discover.ts`.
`web/server/src/handlers/chat-models-discover.ts`.
## Model selection

`web/protocol/src/model-patterns.ts` matches exact or glob patterns and strips
the optional thinking-level suffix. Settings store default provider/model and
enabled-model patterns. The settings UI uses
`web/design/src/components/product/fleet-pi/pi/config-panel/sections/` and
the app query/mutation hooks in
`web/app/src/lib/pi/chat-queries.ts`.

```mermaid
graph TD
    Settings["Settings dialog"] --> Client["chatClient"]
    Client --> Providers["Provider handlers"]
    Client --> Models["Model handlers"]
    Providers --> Store["models.json / auth storage"]
    Models --> Registry["Prime model registry"]
    Registry --> Selection["Session model selection"]
```

## Privacy and errors

Credential fields are write-only from the browser's perspective. Provider
responses contain metadata and configured status, not secret values. The
server converts stale credentials to `AUTH_CREDENTIAL_EXPIRED` with a settings
remediation. Environment names used for provider hints are kept in the server
process and protocol catalog; raw environment values do not cross the
browser boundary.

## Entry points for modification

Add provider IDs and UI metadata in the protocol catalog, then update server
storage/handler logic and settings components. Add schema and tests for custom
provider IDs, OAuth state transitions, model discovery errors, and pattern
matching. Do not log credentials.

## Key source files

| File | Purpose |
| --- | --- |
| `web/protocol/src/provider-catalog.ts` | Provider catalog and instance IDs |
| `web/protocol/src/model-patterns.ts` | Model pattern matching |
| `web/server/src/custom-provider-store.ts` | Custom provider persistence |
| `web/server/src/prime-provider-env-map.ts` | Provider env-var map |
| `web/server/src/handlers/chat-providers.ts` | Provider CRUD |
| `web/server/src/handlers/chat-providers-oauth.ts` | OAuth flow |
| `web/server/src/handlers/chat-models.ts` | Model listing |
| `web/server/src/handlers/chat-models-discover.ts` | Custom model discovery |
| `web/app/src/lib/pi/chat-queries.ts` | Browser queries and mutations |
| `web/design/src/components/product/fleet-pi/pi/settings-dialog.tsx` | Settings composition |

See [configuration](reference--configuration) for settings ownership.
