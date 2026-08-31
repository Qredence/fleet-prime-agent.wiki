# web/protocol: the shared contract package

Active contributors: Zachary BENSALEM

`web/protocol` (`@prime-agent/web-protocol`) is the single source of truth for everything that crosses the browser/server boundary: the chat wire types, the zod schemas that validate them, the Fleet identity and attachment rules, the provider catalog, model-enablement patterns, session-label redaction, and the OpenUI generative-UI contract. Both [web server](packages--web-server) and [web/app](packages--web-app) import it as a workspace source package — there is no build step and no duplicated wire types.

## Purpose

- Type every HTTP request/response body and every `ChatStreamEvent` frame exactly once.
- Provide zod schemas both sides can execute: the server validates requests and generates OpenAPI documentation; the client validates responses and stream frames.
- Own cross-cutting invariants that must not drift: session/project id shapes, attachment size limits, provider ids and env-var names, model glob patterns, OpenUI HTML sandboxing.

## Directory layout and exports

```
web/protocol/
├── src/
│   ├── index.ts                  # barrel re-export of everything below
│   ├── chat-types.ts             # ChatMessage and part types
│   ├── chat-protocol.ts          # wire vocabulary (types + constants)
│   ├── chat-protocol.zod.ts      # zod barrel over src/schemas/*
│   ├── fleet-contract.ts         # Fleet identity, panels, attachments, limits
│   ├── provider-catalog.ts       # provider ids, env vars, instance helpers
│   ├── model-patterns.ts         # enabled-model glob matching
│   ├── session-label.ts          # secret redaction for labels
│   ├── openui-artifact.ts        # HTML artifact validation + CSP normalization
│   ├── openui-signatures.ts      # generated OpenUI component signatures
│   ├── openui-prompt.ts          # buildOpenUIPrompt
│   ├── openui-schema.generated.json
│   └── schemas/                  # zod fragments: z, shared, chat, catalog, settings, misc
└── package.json                  # exports map points at ./src/*.ts (source)
```

The `package.json` `exports` map (`./chat-types`, `./chat-protocol`, `./chat-protocol.zod`, `./openui-artifact`, `./fleet-contract`, `./model-patterns`, `./provider-catalog`, `./session-label`, `./schemas/*`) lets consumers import precisely. Dependencies are `zod`, `@asteasolutions/zod-to-openapi`, and `@openuidev/lang-core`; the only script is `typecheck`.

## Key abstractions

- `ChatMessage` / `ChatMessagePart` (`web/protocol/src/chat-types.ts`) — the transcript shape: `text`, `error`, `image`, `payload`, and open `ChatToolPart` parts (tool category: `kernel | system | mcp | rlm | plan | question | custom`), plus the web-only `source: "local"` echo marker and `ChatStatus`.
- `ChatStreamEvent` (`web/protocol/src/chat-protocol.ts`) — the discriminated union of NDJSON turn frames; see [chat stream event](primitives--chat-stream-event).
- `ChatRequest` — the `POST /api/chat` turn body (message, model selection, mode, `openUI`/`openUIArtifact`, attachments, `planAction`, `streamingBehavior`); `userId`/`userEmail` may appear on the wire but the server strips client-supplied values and injects its own.
- `PrimeAgentSessionPresentation` and its `PrimeAgentArtifact*` / `PrimeAgentRlm*` / `PrimeAgentGoal` / `PrimeAgentRefinement` family — the durable browser-visible session state; see [session presentation](primitives--session-presentation).
- `FleetErrorCode` (12 codes), `FleetErrorEnvelope`, `FleetErrorRemediation`, `NETWORK_DISCONNECTED_MESSAGE` — the typed error vocabulary.
- `FleetAdapterCapabilities` (`protocolVersion`, `schemaRevision`, `features`, currently `reasoning-summary-v1`) and the `FLEET_ADAPTER_CAPABILITIES` constant — forward-tolerant feature gating between server and client.
- `ChatPlanPresentation` — the durable Fleet-owned plan-mode record (assistant message id + `ChatPlanState`).
- `ChatPiSettings` / `ChatPiSettingsUpdate` / `ChatSettingsResponse` — the resolved Pi settings surface (compaction, retry, steering/follow-up modes, transport, skills, packages).
- Catalog types: `ChatModelInfo`, `ChatModelsResponse`, `ChatProviderInfo` (with `PiCustomProviderApi`), OAuth login request/response, resources, workspace trees, slash commands.

## How it works

### Types, schemas, and who consumes them

`chat-protocol.ts` holds the wire types; `chat-protocol.zod.ts` re-exports the zod schemas. The schemas are defined per domain under `web/protocol/src/schemas/`: `z.ts` patches the shared zod instance with `extendZodWithOpenApi`, `shared.ts` re-exports it (so every fragment evaluates the patch first) and defines the enums (`ChatModeSchema`, `ChatThinkingLevelSchema`, `ChatTransportSchema`, `ChatDeliveryModeSchema`), `chat.ts` covers messages, stream events, presentations, dialogs, and plans, `catalog.ts` covers models/providers/workspace/resources/slash commands, `settings.ts` the Pi settings, and `misc.ts` the health/error responses. Every schema carries `.openapi()` metadata.

```mermaid
graph LR
    D["prime-agent daemon"] -- "engine events" --> EM["event-mapper (web/server)"]
    EM -- "produces" --> T["ChatStreamEvent types + schemas"]
    B["Browser (web/app)"] -- "validates frames/responses" --> Z["zod schemas"]
    B -- "sends ChatRequest" --> S["web/server handlers"]
    S -- "validates requests, serves OpenAPI" --> Z
    S -- "persists/read" --> P["sessions, projects, presentations"]
```

Concretely: the server's `event-mapper.ts` produces `ChatStreamEvent`s from engine events; the client's `readChatStream` validates structural frames with `ChatStreamEventSchema` and `fetchValidatedJson` validates every response; the server's handlers validate request bodies (`ChatRequestSchema` enforces the per-turn attachment budget) and can render the schemas as OpenAPI via zod-to-openapi. Client-only reducers (e.g. `applyChatStreamEvent`) and design-package renderers all consume the same types.

### Fleet contract: identity, panels, attachments

`web/protocol/src/fleet-contract.ts` defines what only Fleet cares about:

- **Opaque ids**: `SessionIdSchema` and `ProjectIdSchema` (1–160 chars, `[A-Za-z0-9][A-Za-z0-9._:-]*`). A `ProjectId` is server-owned; the browser must never infer a path from it.
- **Projects**: `ProjectSummary`, `ProjectListResponse`, `ProjectCreateRequest` (path or `directoryToken` required), rename, and `ProjectForkRequest/Response` for forking a session into another project, plus `ProjectDirectoryBrowseResponse` entries carrying opaque `directoryToken`s for safe directory picking.
- **Panels**: `RightPanelIdSchema` (`resources | workspace | artifacts | session-insights`) and `OpenPanelActionSchema` — a `relativePath` is only valid for the workspace and artifacts panels and must satisfy `WorkspaceRelativePathSchema` (no absolute paths, no `..` segments, no NUL, backslashes normalized).
- **Attachments**: `MAX_ATTACHMENT_BYTES` (25 MiB per file) and `MAX_TURN_ATTACHMENT_BYTES` (100 MiB per turn, enforced by a `superRefine` on `ChatRequestSchema`). The `ChatAttachment` discriminated union covers `UploadedAttachment` (server-issued UUID `attachmentId`, from the multipart upload) and `WorkspaceAttachment` (workspace-relative reference).
- **Legacy Fleet event vocabulary**: `ChatToolPartSchema` (a `kind`-discriminated union: shell, ipython, file, search, mcp, plan, todo, generic) and `ChatEventSchema` (text/reasoning/lifecycle/tool/approval/question/plan/todo/citation/attachment/openui/completion/interruption/error). Exported as `FleetChatToolPart`/`ChatEvent` from the barrel and pinned by `web/server/src/__tests__/fleet-contract.test.ts`; the live turn stream uses `ChatStreamEvent`, not this union.
- `SessionRef`, `SessionSummary`, `OpenUIActionSchema`, `AttachmentUploadMetadataSchema`.

### Provider catalog and model patterns

`web/protocol/src/provider-catalog.ts` is the credential surface for [providers and models](features--providers-and-models):

- `PI_PROVIDER_CATALOG` — the 16 Settings rows with their single detection env var (e.g. `openai` → `OPENAI_API_KEY`, `github-copilot` → `GITHUB_COPILOT_TOKEN` with `authType: "oauth"`).
- Instance ids: the reserved `openai-chat-completions` slot plus named instances `openai-chat-completions+<slug>`, and general custom providers `custom+<slug>`. Helpers `toInstanceSlug`, `toOccInstanceSlug`, `toOccInstanceId`, `toCustomProviderId`, and `allocateProviderId` keep id allocation identical across the Postgres-backed and local file stores; `normalizeCustomProviderInstance` canonicalizes `api` + `modelIds`.
- `PI_CUSTOM_PROVIDER_APIS` is typed off `PiCustomProviderApi` (`openai-completions | openai-responses | anthropic-messages | google-genai`) with a keyed record that fails to compile if a family is added without registering it.
- `PI_LLM_RUNTIME_PROVIDER_IDS` mirrors the upstream Pi provider id list (`@earendil-works/pi-ai` `env-api-keys.ts`); an integrity test fails if they diverge. `INFRA_PROVIDER_IDS`, `CREDENTIAL_UI_PROVIDERS`, `LLM_PROVIDER_ENV_SCRUB_IDS`, and `PROVIDER_ENV_SCRUB_VAR_NAMES` derive the UI filter and the server-side env scrubbing list from it.

`web/protocol/src/model-patterns.ts` implements enabled-model filtering: `isModelPatternEnabled` (an `undefined` pattern list allows all, an empty list denies all), `modelMatchesPattern` (case-insensitive; `*`/`?` globs; candidates compared against `id`, `modelId`, `name`, `key`, and `provider/modelId` / `provider/id` forms), `stripThinkingLevel` (a trailing `:<level>` is removed only when it names a real `ChatThinkingLevel`), and the `modelPattern(provider, modelId)` builder. The server's model handler filters the catalog with it; the Settings UI edits the same patterns.

### Session labels

`web/protocol/src/session-label.ts` exports `redactSessionLabelSecrets`, which scrubs credential-shaped values (`sk-…`, `github_pat_`/`ghp…`, `xox…`, `AIza…`) and named `api key:`/`token:`/`password:` style pairs before a transcript-derived label reaches browser chrome. The server applies it when building project/session listings (titles and first messages in `web/server/src/handlers/projects.ts`); the client renders labels as-is.

### The OpenUI contract

Four modules define the generative-UI language (see [OpenUI artifacts](features--openui-artifacts)):

- `openui-signatures.ts` — generated (`web/design/scripts/generate-openui-contract.ts`, header says "do not edit"): a `PromptSpec` from `@openuidev/lang-core` listing every component signature (`Root`, `Stack`, `Card`, `PanelAction`, `Metric`, charts, `DataTable`, `Todo`, `Citation`, `HtmlArtifact`, …) with descriptions and JSON-schema properties. `openui-schema.generated.json` is the machine-readable companion.
- `openui-prompt.ts` — `buildOpenUIPrompt(mode, { artifact })` assembles the engine prompt: preamble ("openui-lang blocks inside normal chat responses"), the fenced ```openui rule with `root = Root(...)` first, base rules (positional arguments, reactive `$variables`, `@`-prefixed functions, `Action([...])` compositions, `PanelAction` restrictions), mode-specific rules (`PLAN_RULES` vs `AGENT_RULES`), and `ARTIFACT_RULES` (exactly one `HtmlArtifact` with inline CSS/JS only) when `artifact: true`. The server calls this from `prime-bridge.ts` to build OpenUI instructions for the engine.
- `openui-artifact.ts` — `OpenUIHtmlArtifactPayload` (`{ title, document }`) and `validateAndNormalizeOpenUIHtmlArtifact`: enforces the 1 MiB `MAX_OPENUI_HTML_ARTIFACT_BYTES` cap (413 on overflow), rejects forbidden elements (`link`, `iframe`, `form`, …), meta refresh, custom CSP metas, event-handler attributes, external scripts, CSS `@import`/unsafe `url()` (linear-time scanner), unsafe resource schemes, network APIs (`fetch`, `WebSocket`, `window.open`, location mutation), and `download`/`target` attributes; then injects the canonical CSP meta into `<head>` so the document is safe in an allow-scripts, opaque-origin iframe. The server's artifact upsert handler runs it before persisting.

## Integration points

- [web server](packages--web-server): consumes types + schemas everywhere; `event-mapper` produces stream events, handlers validate requests, `prime-bridge` builds OpenUI prompts.
- [web/app](packages--web-app): `chatClient` and the stream reducer validate against these schemas; see [the typed HTTP/SSE client](packages--web-app--api-client) and [client chat state](packages--web-app--chat-state).
- [web protocol consumers in design](packages--web-design): tool-card and panel renderers consume the part/presentation types.
- [data models](reference--data-models): the persisted shapes these types mirror.
- [patterns](how-to-contribute--patterns-and-conventions): schema-first changes start here.

## Entry points for modification

- Wire change: update the type in `web/protocol/src/chat-protocol.ts` (or `fleet-contract.ts`), the matching schema in `web/protocol/src/schemas/`, then fix both consumers — the package compiles as source, so typecheck catches drift on both sides.
- New provider row: add it to `PI_PROVIDER_CATALOG`, decide whether it is infra (`INFRA_PROVIDER_IDS`), and update `PI_LLM_RUNTIME_PROVIDER_IDS`/scrub lists together with upstream Pi.
- New OpenUI component: regenerate `openui-signatures.ts` via the generator script rather than hand-editing; extend `ARTIFACT_RULES`/prompt rules only in `openui-prompt.ts`.
- Sandbox rule change: `openui-artifact.ts` is security-sensitive — extend `web/server/src/__tests__/openui-artifact.test.ts` alongside.
- Export surface: keep `index.ts` as the barrel; add module-specific export paths in `package.json` when a consumer needs a narrow import.

## Key source files

| File | Purpose |
| --- | --- |
| `web/protocol/src/chat-protocol.ts` | Wire vocabulary: stream events, requests, settings, presentations, providers, errors |
| `web/protocol/src/chat-types.ts` | `ChatMessage`, message parts, `ChatStatus` |
| `web/protocol/src/chat-protocol.zod.ts` | Zod schema barrel (re-exports `src/schemas/*`) |
| `web/protocol/src/schemas/` | Domain zod fragments with `.openapi()` metadata (`z`, `shared`, `chat`, `catalog`, `settings`, `misc`) |
| `web/protocol/src/fleet-contract.ts` | Ids, projects, panels, attachments, limits, legacy event union |
| `web/protocol/src/provider-catalog.ts` | Provider catalog, instance ids, env scrub lists |
| `web/protocol/src/model-patterns.ts` | Enabled-model glob matching |
| `web/protocol/src/session-label.ts` | Secret redaction for session labels |
| `web/protocol/src/openui-signatures.ts` | Generated OpenUI component signatures (`PromptSpec`) |
| `web/protocol/src/openui-prompt.ts` | `buildOpenUIPrompt` for engine instructions |
| `web/protocol/src/openui-artifact.ts` | HTML artifact validation and CSP normalization |
| `web/protocol/src/index.ts` | Public barrel and export surface |
