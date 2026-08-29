# Web protocol

Active contributors: Zachary BENSALEM

`@prime-agent/web-protocol` (`web/protocol/`) is the single typed contract between the browser and the adapter server. It has no workspace dependencies: `app`, `design`, and `server` all import it, and nothing imports back. It ships TypeScript source directly (`main` points at `./src/index.ts`), so all three consumers type-check the same files, and it depends only on `zod`, `@asteasolutions/zod-to-openapi`, and `@openuidev/lang-core`.

## Purpose

Define, once, everything that crosses the HTTP boundary: the `ChatStreamEvent` frame union streamed by `POST /api/chat`, the message/part shapes rendered by the browser, request/response types for sessions, models, providers, settings, projects, and workspace, the Fleet error envelope with remediation actions, adapter capability advertisement, session presentation records, and zod schemas used for runtime validation and OpenAPI documentation. When a change needs runtime state in the browser, it goes through a new wire field here first; see [Patterns and conventions](how-to-contribute--patterns-and-conventions).

## Directory layout

```
web/protocol/
├── package.json                  # exports map with per-module subpaths
├── src/
│   ├── index.ts                  # flat re-export surface
│   ├── chat-protocol.ts          # core wire types (787 lines)
│   ├── chat-types.ts             # ChatMessage and message part types
│   ├── chat-protocol.zod.ts      # aggregated zod schema exports
│   ├── fleet-contract.ts         # zod-first contracts: ids, projects, attachments, chat events
│   ├── openui-artifact.ts        # HTML artifact validation and CSP normalization
│   ├── openui-prompt.ts          # OpenUI prompt builder (rules per mode)
│   ├── openui-signatures.ts      # generated component signature spec
│   ├── provider-catalog.ts       # provider catalog, instance ids, env scrub lists
│   ├── model-patterns.ts         # enabled-model glob matching
│   ├── session-label.ts          # credential redaction for session labels
│   └── schemas/                  # per-domain zod schemas (chat, catalog, settings, shared, misc, z)
```

The `exports` map exposes subpaths (`./chat-protocol`, `./fleet-contract`, `./openui-artifact`, `./model-patterns`, `./provider-catalog`, `./session-label`, `./schemas/*`) so server code can import zod-heavy modules without pulling prompt builders into the browser bundle.

## Key abstractions

| Abstraction | Module | Purpose |
| --- | --- | --- |
| `ChatStreamEvent` | `chat-protocol.ts` | Discriminated union of NDJSON turn frames: `start`, `delta`, `tool`, `rlm`, `plan`, `state`, `queue`, `thinking` (legacy), `presentation`, `message`, `payload`, `reasoning`, `compaction`, `retry`, `done`, `error` |
| `ChatMessage` / `ChatMessagePart` | `chat-types.ts` | Rendered message shape: text, error, image, payload, and tool parts with a `ChatToolCategory` (kernel, system, mcp, rlm, plan, question, custom) |
| `FleetErrorEnvelope` | `chat-protocol.ts` | Structured error with 12 `FleetErrorCode` values and an optional `FleetErrorRemediation` action (`open_settings_tab`, `restart_kernel`, `retry_turn`, `compact_context`, `expand_budget`, `reconnect`) |
| `FLEET_ADAPTER_CAPABILITIES` | `chat-protocol.ts` | Constant advertised in `start` and `connected` frames: `protocolVersion: 1`, `schemaRevision: 1`, features `["reasoning-summary-v1"]` |
| `PrimeAgentSessionPresentation` | `chat-protocol.ts` | Durable session record: goal, recap, RLM tree/children, userBash runs, refinements, artifact runs |
| `ChatPiSettings` | `chat-protocol.ts` | Editable Pi settings surface (compaction, retry, delivery modes, resources, transport) |
| `ProjectIdSchema` / `SessionIdSchema` | `fleet-contract.ts` | Opaque identifier schemas; the browser must never infer a path from a ProjectId |
| `MAX_ATTACHMENT_BYTES` / `MAX_TURN_ATTACHMENT_BYTES` | `fleet-contract.ts` | 25 MiB per file, 100 MiB per turn |
| `validateAndNormalizeOpenUIHtmlArtifact` | `openui-artifact.ts` | Validates model-generated HTML and injects the artifact CSP |
| `PI_PROVIDER_CATALOG` | `provider-catalog.ts` | Settings credential surface with env-var detection per provider |
| `isModelPatternEnabled` | `model-patterns.ts` | Glob/exact matching of models against enabled-model patterns |
| `redactSessionLabelSecrets` | `session-label.ts` | Strips credential-shaped strings before labels reach browser chrome |

## How it works

### Wire types and frames

`chat-protocol.ts` declares the turn lifecycle as a discriminated union on `type`. A turn begins with `start` (carrying `runId`, `sessionId`, and `adapterCapabilities`), streams content through `delta`/`tool`/`rlm` frames plus `plan`/`state`/`queue` lifecycle signals and `compaction`/`retry` progress, and ends with `done` (final message plus optional presentation snapshot) or `error`. The `ChatConnectedFrame` opens the SSE replay channel and re-advertises capabilities. Capability advertisement is forward-tolerant: a newer adapter may raise `schemaRevision` or append unknown features, and consumers only gate on values they know.

The `ChatThinkingEvent` frame is kept only for older adapters; current adapters never emit raw provider thinking (the `reasoning-summary-v1` feature replaces it with controlled `ChatReasoningPresentation` steps). The `ChatRequest` body type documents that `userId`/`userEmail` may appear on the wire for OpenAPI documentation but are stripped server-side and only set from the authenticated session.

Message parts in `chat-types.ts` are browser-safe projections: `ChatPayloadPart` represents payloads the Prime Agent TUI would render inline, and `ChatToolPart` carries categorization, tool name, state, input/output, and duration.

### Zod schemas

Schemas live per-domain under `src/schemas/` and are aggregated by `chat-protocol.zod.ts`. `schemas/z.ts` patches zod with the zod-to-openapi `.openapi()` extension before any other schema module evaluates, so every schema doubles as OpenAPI metadata for the API docs; `schemas/shared.ts` defines the base enums (chat mode, plan action, thinking level, transport, delivery mode) and re-exports the patched instance. `schemas/chat.ts` (736 lines) mirrors the full frame union and presentation types, `schemas/catalog.ts` covers models/providers/resources/workspace responses, `schemas/settings.ts` covers `ChatPiSettings` and its partial update shape, and `schemas/misc.ts` defines health/error responses.

`fleet-contract.ts` is the zod-first half of the package: identifiers (`SessionIdSchema`/`ProjectIdSchema` with length and character-set bounds), project summaries and directory browse responses built on opaque `directoryToken` values, the contained-path `WorkspaceRelativePathSchema` (rejects absolute paths, NULs, and `..` segments), attachment schemas (discriminated union of workspace and upload kinds, size-capped), the structured `ChatEventSchema` used for contract testing, and `OpenPanelActionSchema` with its panel/relativePath refinement. `ChatRequestSchema` in `schemas/chat.ts` enforces the per-turn attachment cap with a `superRefine` against `MAX_TURN_ATTACHMENT_BYTES`.

The TypeScript types in `chat-protocol.ts` and the zod schemas are parallel declarations kept in sync by review and by the adapter parity tests; the index barrel renames the zod-inferred `ChatToolPart` to `FleetChatToolPart` to avoid colliding with the looser engine-projection type from `chat-types.ts`.

### OpenUI artifact validation

`openui-artifact.ts` validates model-generated HTML documents without parsing them in the host page: a 1 MiB byte cap (`MAX_OPENUI_HTML_ARTIFACT_BYTES`), forbidden elements (link/iframe/object/embed/base/form/portal/frameset), inline event handlers, external scripts and CSS imports, unsafe resource schemes, network APIs, and download/target attributes, then normalizes the document to carry the strict CSP meta tag (`default-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline'; img-src data:; ...`). The scanners are linear-time; a previous CSS `url()` regex backtracked quadratically and was replaced by an explicit scanner. See [OpenUI artifacts](features--openui-artifacts) for the rendering pipeline and [Security](security) for the policy rationale.

The companion `openui-prompt.ts` builds the model instructions (`buildOpenUIPrompt` with agent/harness/plan/plan-execution modes and an artifact variant) from the component spec in `openui-signatures.ts`, a 1009-line file generated by `web/design/scripts/generate-openui-contract.ts` that lists every OpenUI component signature the renderer supports.

### Provider and model helpers

`provider-catalog.ts` defines the Settings credential catalog (`PI_PROVIDER_CATALOG` with one detection env var per provider), OCC (OpenAI Chat Completions) and general custom provider instance id schemes (`openai-chat-completions+<slug>`, `custom+<slug>`) with slug normalization and collision-safe allocation, the full `PI_LLM_RUNTIME_PROVIDER_IDS` list mirrored from the engine's env-api-keys module, and the env-var scrub lists used to keep org credentials out of chat tools. `model-patterns.ts` implements enabled-model filtering: case-insensitive glob or exact matching against `id`/`name`/`key`/`provider/modelId` forms, with optional `:<thinkingLevel>` suffix stripping and a bounded compiled-regex cache. `session-label.ts` redacts secret-shaped values (provider key prefixes, named `password=`/`token=` pairs) from transcript-derived session labels.

## Integration points

- [Web server](web-server/index.md) validates requests and emits frames against these types; `event-mapper.ts` produces `ChatStreamEvent` values and `FleetErrorEnvelope` instances.
- [Web app](web-app/index.md) reducers and hooks (`chat-stream-state`, `use-pi-chat`) consume the same union; the API route reference in [Web API](api--web-api) documents the endpoint surface built on these schemas.
- [Web design](web-design/index.md) renders `ChatMessage`/`ChatToolPart` shapes and the OpenUI artifact documents; it also generates `openui-signatures.ts`.
- The daemon-side engine contract is separate and upstream-owned; see [Daemon protocol](api--daemon-protocol). This package only defines the Fleet wire contract.
- Adapter capability changes follow the versioned baseline in `web/docs/architecture/fleet-adapter-contract-v1.md`.

## Entry points for modification

| Change | Where |
| --- | --- |
| New stream frame or wire field | Add to the `ChatStreamEvent` union in `chat-protocol.ts`, mirror in `schemas/chat.ts`, update mapper and browser reducer, run adapter parity tests |
| New error code or remediation action | Extend `FleetErrorCode`/`FleetErrorRemediationAction` and the matching zod enums |
| Capability advertisement change | `FLEET_ADAPTER_CAPABILITIES`, bumping `schemaRevision` for breaking shape changes |
| Attachment or project identifier rules | `fleet-contract.ts` schemas |
| Artifact CSP or size policy | `openui-artifact.ts`; coordinate with [Security](security) |
| OpenUI component surface | regenerate `openui-signatures.ts` from the design package script |
| Provider catalog entry | `provider-catalog.ts`; check the integrity test against `PI_LLM_RUNTIME_PROVIDER_IDS` |

## Key source files

| File | Role |
| --- | --- |
| `web/protocol/src/chat-protocol.ts` | Core wire types: frames, error envelopes, capabilities, presentation, settings, request/response shapes |
| `web/protocol/src/chat-types.ts` | Browser message and part types |
| `web/protocol/src/chat-protocol.zod.ts` | Aggregated zod schema exports |
| `web/protocol/src/fleet-contract.ts` | Zod contracts: ids, projects, directory browse, attachments, workspace paths |
| `web/protocol/src/schemas/chat.ts` | Frame and request schemas with attachment cap enforcement |
| `web/protocol/src/schemas/catalog.ts` | Model, provider, resource, workspace response schemas |
| `web/protocol/src/schemas/settings.ts` | Pi settings schemas |
| `web/protocol/src/schemas/shared.ts` | Base enums and the OpenAPI-patched zod instance |
| `web/protocol/src/openui-artifact.ts` | HTML artifact validator, CSP constant, 1 MiB cap |
| `web/protocol/src/openui-prompt.ts` | OpenUI prompt builder |
| `web/protocol/src/openui-signatures.ts` | Generated component signature spec |
| `web/protocol/src/provider-catalog.ts` | Provider catalog, instance id helpers, env scrub lists |
| `web/protocol/src/model-patterns.ts` | Enabled-model pattern matching |
| `web/protocol/src/session-label.ts` | Session label secret redaction |
| `web/protocol/src/index.ts` | Public export barrel |
| `web/protocol/package.json` | Package manifest with per-module subpath exports |

## Related

- [Packages overview](packages) for workspace layout and dependency direction
- [Architecture](overview--architecture) for where the protocol sits in the layer map
- [Web API](api--web-api) for the HTTP endpoints consuming these types
- [OpenUI artifacts](features--openui-artifacts) and [Security](security) for artifact rendering policy
