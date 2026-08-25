# Web protocol

Active contributors: Zachary BENSALEM

## Purpose

`web/protocol` (`@prime-agent/web-protocol`) is the wire contract between the Fleet browser code and `web/server`. It defines every type and Zod schema that crosses HTTP (NDJSON turn stream, SSE replay channel, REST JSON), plus pure helpers used by both sides: provider catalog metadata, model-pattern matching, session-label redaction, and the generated OpenUI prompt spec.

Two rules define the package:

1. **Engine-free.** It has zero dependencies on `@earendil-works/*` and must never gain any. Both `web/app`/`web/design` (browser) and `web/server` (Node) import it, so it can only depend on `zod`, `@asteasolutions/zod-to-openapi`, and `@openuidev/lang-core`. The engine-facing translation happens exclusively in `web/server/src/event-mapper.ts`.
2. **Forward-tolerant.** Optional capability-gated fields (`adapterCapabilities`, `sessionReset`, unknown feature strings) let newer adapters talk to older clients; consumers gate only on values they know. This is codified in `web/docs/architecture/fleet-adapter-contract-v1.md`.

## Directory layout

```
web/protocol/
├── package.json                  # @prime-agent/web-protocol; subpath exports per module
└── src/
    ├── index.ts                  # Barrel re-exporting chat-protocol, chat-types, fleet-contract,
    │                             #   model-patterns, openui-prompt, provider-catalog, session-label
    ├── chat-protocol.ts          # ChatStreamEvent union + all request/response/presentation types
    ├── chat-protocol.zod.ts      # Zod mirrors of the protocol types (re-exported from schemas/)
    ├── chat-types.ts             # ChatMessage / ChatMessagePart / ChatToolPart primitives
    ├── fleet-contract.ts         # Session/project identity, attachments, ChatEvent legacy union
    ├── model-patterns.ts         # Glob/exact enabled-model pattern matching
    ├── provider-catalog.ts       # Settings provider catalog + id prefixes + env scrub lists
    ├── session-label.ts          # Secret redaction for transcript-derived labels
    ├── openui-signatures.ts      # GENERATED PromptSpec (component signatures + JSON schema)
    ├── openui-schema.generated.json  # GENERATED JSON schema twin
    ├── openui-prompt.ts          # buildOpenUIPrompt(mode) over the generated spec
    └── schemas/
        ├── z.ts                  # zod instance patched with .openapi()
        ├── shared.ts             # Re-exports patched z; shared enums + primitive schemas
        ├── chat.ts               # Stream event / message / presentation schemas
        ├── settings.ts           # Pi settings schemas
        ├── catalog.ts            # Models/providers/resources/workspace response schemas
        └── misc.ts               # ErrorResponseSchema, HealthResponseSchema
```

Subpath exports (`package.json`): `.`, `./chat-types`, `./chat-protocol`, `./chat-protocol.zod`, `./fleet-contract`, `./model-patterns`, `./provider-catalog`, `./session-label`, `./schemas/*`. Browser code imports narrow subpaths (e.g. `@prime-agent/web-protocol/chat-protocol`) to keep bundles small.

## Key abstractions

### `ChatStreamEvent` (`web/protocol/src/chat-protocol.ts`)

The discriminated union carried by both transports. A turn begins with `start`, mixes content/lifecycle frames, and ends with `done` or `error`.

| Frame | Shape | Purpose |
|---|---|---|
| `start` | `{type:"start", id, runId, sessionId, requestKind?, sessionReset?, diagnostics?, adapterCapabilities?}` | Turn handshake; carries capability negotiation. |
| `delta` | `{type:"delta", text, messageId?}` | Incremental assistant text. |
| `tool` | `{type:"tool", part: ChatToolPart, messageId?}` | Tool card update; `part.state` walks `input-streaming` -> `output-available`\|`output-error`. |
| `message` | `{type:"message", message: ChatMessage}` | Complete message (e.g. hydrated user message). |
| `plan` | `{type:"plan", mode, executing, completed, total, state}` | Plan-mode progress. |
| `state` | `{type:"state", state:{name, message?}}` | Lifecycle ticks: `agent_start`, `agent_settled`, `turn_start/end`, ... The SSE overflow signal is `state {name:"agent_settled", message:"resync-required"}`. |
| `queue` | `{type:"queue", steering[], followUp[]}` | Steer/follow-up queue snapshot. |
| `reasoning` | `{type:"reasoning", presentation: ChatReasoningPresentation, messageId?}` | Controlled progress summary (`reasoning-summary-v1`). Phases: `waiting/context/planning/executing/responding/recovering/complete/error`; steps are fixed Fleet copy and can never contain raw model thought text. |
| `compaction` | start `{phase:"start", reason}` / end `{phase:"end", reason, aborted, willRetry, errorMessage?}` | Context compaction progress. |
| `retry` | start `{phase:"start", attempt, maxAttempts, delayMs}` / end `{phase:"end", success, attempt, finalError?}` | Auto-retry progress. |
| `presentation` | `{type:"presentation", sessionId, presentation: PrimeAgentSessionPresentation}` | Full revision-incremented snapshot: user bash runs, RLM children, refinements, goal, recap, artifact runs. |
| `thinking` | legacy | Accepted from older adapters; browsers must ignore it. Current adapters never emit it. |
| `done` | `{type:"done", runId, message: ChatMessage, sessionId, requestKind?, sessionReset?}` | Terminal success with the final assistant message. |
| `error` | `{type:"error", message, runId?}` | Terminal failure. |

`requestKind: "session-command"` marks non-turn completions (e.g. `/refine`, `/compact` synthetic done frames).

### Message primitives (`web/protocol/src/chat-types.ts`)

`ChatMessage = {id, role: "user"|"assistant", parts, createdAt?, source?}` where parts are `ChatTextPart | ChatErrorPart | ChatImagePart | ChatToolPart`. `ChatToolPart` is deliberately loose on this side (`{type: string, toolCallId?, state?, input?, output?, result?}`) because part types mirror engine tool names PascalCased by the server (`tool-Bash`, `tool-IPython`, `tool-Question`, `tool-FleetReasoning`, ...); rendering dispatch lives in `web/design`.

### Capability negotiation

`FLEET_ADAPTER_CAPABILITIES = {protocolVersion: 1, schemaRevision: 1, features: ["reasoning-summary-v1"]}` — advertised in the POST `start` frame and re-advertised in the SSE `connected` frame. `FleetAdapterFeature` allows unknown strings so future features degrade gracefully.

### Zod schema organization (`web/protocol/src/schemas/`)

`schemas/z.ts` extends the zod instance with OpenAPI metadata once; `schemas/shared.ts` re-exports that patched instance so every fragment module sees `.openapi()` registered regardless of import order. Domain files then compose:

- `schemas/chat.ts` — mirrors of everything in `chat-protocol.ts` (`ChatStreamEventSchema`, `ChatRequestSchema`, `ChatNewRequestSchema`, presentation schemas, ...). Handlers validate request bodies here (`ChatRequestSchema.parse(...)` in `web/server/src/handlers/chat.ts`).
- `schemas/settings.ts` — `ChatPiSettings*` schemas.
- `schemas/catalog.ts` — models/providers/resources/workspace responses.
- `schemas/misc.ts` — error and health envelopes.
- `chat-protocol.zod.ts` aggregates and re-exports them under one subpath.

The plain-TS types in `chat-protocol.ts` remain the source of truth for readers; the Zod layer exists for runtime validation at trust boundaries and OpenAPI generation.

### Provider catalog (`web/protocol/src/provider-catalog.ts`)

- `PI_PROVIDER_CATALOG` — user-facing credential rows (id, display name, env var, optional `authType: "oauth"`), e.g. `openai`/`OPENAI_API_KEY`, `github-copilot` (OAuth).
- `INFRA_PROVIDER_IDS` — config-only rows excluded from credential UI (Daytona, OCC base-url/model companions).
- Id schemes: reserved `openai-chat-completions` slot, named instances `openai-chat-completions+<slug>` (`OCC_INSTANCE_ID_PREFIX`), general custom providers `custom+<slug>` (`CUSTOM_PROVIDER_ID_PREFIX`); helpers `isOccProviderId`, `isCustomProviderId`, `toInstanceSlug`, `toOccInstanceId`, `toCustomProviderId`, and `allocateProviderId` (slug, `-2`, `-3`, ..., timestamp fallback).
- API families: `PiCustomProviderApi = "openai-completions" | "openai-responses" | "anthropic-messages" | "google-genai"` with `isOccFamilyApi` (OpenAI-compatible families eligible for `/v1/models` discovery).
- `PI_LLM_RUNTIME_PROVIDER_IDS` + `PROVIDER_ENV_SCRUB_VAR_NAMES` — mirrored from pi-ai's env map; these vars are scrubbed on Vercel so org keys never reach chat or bash tools. An integrity test fails when this list drifts from upstream.

### Model patterns (`web/protocol/src/model-patterns.ts`)

`isModelPatternEnabled(model, patterns)` gates the models list: `undefined` allows all, `[]` denies all, otherwise a model passes when it matches at least one pattern. Matching is case-insensitive against id, modelId, name, key, and `provider/modelId` forms; `*`/`?` act as globs (compiled regexes cached, bounded cache); other patterns match exactly. A trailing `:<level>` suffix is stripped only when it names a real thinking level, so `openai:gpt-4o` stays intact while `gpt-4o:high` matches `gpt-4o`. `modelPattern(provider, modelId)` builds the canonical form.

### Session labels (`web/protocol/src/session-label.ts`)

`redactSessionLabelSecrets(label)` strips credential-shaped values (`sk-…`, `ghp_…`/`github_pat_…`, `xox…-…`, `AIza…`, plus `api key = …` style assignments) before transcript-derived titles reach browser chrome. Applied by `web/server/src/handlers/projects.ts` when listing sessions/projects.

### `fleet-contract.ts`

Identity and attachment contracts shared by browser and server:

- `SessionIdSchema` / `ProjectIdSchema` — opaque, length-bounded ids; `ProjectId` is explicitly server-owned ("the browser must never infer a path from it").
- Project CRUD/browse schemas including 10-minute `directoryToken`s for the folder picker.
- `WorkspaceRelativePathSchema` — normalizes backslashes, rejects absolute paths, NUL bytes, and any `..` segment.
- Attachments: `WorkspaceAttachmentSchema` vs `UploadedAttachmentSchema` discriminated on `kind`, with limits `MAX_ATTACHMENT_BYTES` (25 MiB) and `MAX_TURN_ATTACHMENT_BYTES` (100 MiB).
- Legacy `ChatEvent` union + typed `ChatToolPart` variants (shell/ipython/file/search/mcp/plan/todo/generic) — an earlier generation contract still exported for compatibility.
- UI action schemas: `OpenPanelActionSchema` (trusted local panel navigation), `OpenUIActionSchema` (generated-UI interactions).

### OpenUI signatures and generated schema

`openui-signatures.ts` and `openui-schema.generated.json` are generated artifacts (both headed "do not edit") describing the OpenUI component library the model may emit: layout (`Root`, `Stack`, `Grid`, `Group`), content (`Card`, `Text`, `Table`, charts, `DataTable`, `MetricGroup`), interactive (`Input`, `Select`, `Switch`, `Modal` with `$binding` reactive state, `Button`, `Action([...])` compositions), and Fleet-specific trusted components (`PanelAction` limited to Resources/Workspace/Artifacts panels with workspace-relative paths, read-only `Todo`, safe external `Citation`).

Regeneration loop: the source of truth is `openUILibrary` in `web/design/src/components/openui/openui-library`. Run `pnpm --dir web --filter @prime-agent/web-design generate:openui-contract` to rewrite both generated files (biome-formatted), or `check:openui-contract` (same script with `--check`) in CI to fail on staleness. `web/protocol/src/openui-prompt.ts` consumes the generated `PromptSpec` via `buildOpenUIPrompt(mode)` (`agent` | `harness` | `plan` | `plan-execution`), producing the system-prompt fragment `web/server/src/prime-bridge.ts` appends through the resource loader's `appendSystemPromptOverride` — mode rules differ (Plan mode forbids OpenUI actions; agent modes enable tool calls).

## How it works

Who imports this package, and how:

- **Browser** (`web/app`, `web/design`): imports types (`ChatStreamEvent`, `ChatMessage`, project/session schemas) and pure helpers (`model-patterns`, `provider-catalog`) to render streams and build requests. ~84 files under `web/app/src` and `web/design/src` reference it. It must not import `@earendil-works/*`; anything engine-shaped arrives already translated as protocol frames.
- **Server** (`web/server`): imports the same types plus the Zod layer for validating request bodies (`chat.ts`, `chat-new.ts`, `chat-providers.ts`, `projects.ts`, ...) and the helpers (`redactSessionLabelSecrets`, `isModelPatternEnabled`, catalog id helpers). It maps engine events into this package's shapes and never invents ad-hoc wire fields.
- **Tests**: `web/server/src/__tests__/fleet-contract.test.ts` asserts server conformance to the contract; app-side reducer tests assert client tolerance of old/new frames.

Data flow for a turn: browser POSTs a body validated by `ChatRequestSchema` -> server translates `AgentSessionEvent`s into `ChatStreamEvent[]` -> frames travel NDJSON/SSE -> browser reducers apply them idempotently keyed by run/message/tool identity -> terminal `done` reconciles the streamed bubble with the canonical hydrated message id (`${sessionId}-mN`).

## Integration points

- `droid-wiki/packages/web-server.md` — the consumer/producer of every frame defined here.
- `droid-wiki/packages/web-app.md` — browser consumption and reducer behavior.
- `droid-wiki/features/streaming-chat.md` — end-to-end flow over these frames.
- `web/docs/architecture/fleet-adapter-contract-v1.md` — versioning and evolution rules this package implements (`FLEET_ADAPTER_CAPABILITIES`).
- Engine syncs: when upstream renames events or changes `AgentSessionEvent`, only `web/server`'s mapper changes; this package changes only if the wire surface itself evolves (then bump `schemaRevision` per the contract).

## Entry points for modification

- New frame type: add the TS type to `src/chat-protocol.ts`, the Zod mirror to `src/schemas/chat.ts` (exported via `chat-protocol.zod.ts`), emit it from `web/server/src/event-mapper.ts`, and handle it in the browser reducer. Keep new behavior optional/capability-gated.
- New request field: extend the request type and its schema together; strip client-supplied identity fields server-side rather than trusting them.
- Provider catalog change: update `PI_PROVIDER_CATALOG` / runtime id lists and keep the Vercel scrub list consistent (integrity tests enforce the mirror).
- Generated OpenUI artifacts: edit `web/design/src/components/openui/openui-library`, then regenerate; never hand-edit `openui-signatures.ts` / `openui-schema.generated.json`.
- Never introduce an `@earendil-works/*` dependency here; if a type seems needed, define the wire shape locally and convert in `web/server`.

## Key source files

- `web/protocol/src/chat-protocol.ts` — `ChatStreamEvent` union, presentations, capabilities (~600 lines).
- `web/protocol/src/chat-types.ts` — message/part primitives.
- `web/protocol/src/chat-protocol.zod.ts` + `web/protocol/src/schemas/*` — validation layer.
- `web/protocol/src/fleet-contract.ts` — identity, attachments, legacy event union.
- `web/protocol/src/provider-catalog.ts` — credential catalog and id schemes.
- `web/protocol/src/model-patterns.ts` — enabled-model gating.
- `web/protocol/src/openui-prompt.ts` (+ generated siblings) — generative-UI prompt contract.
- `web/protocol/src/session-label.ts` — secret redaction.
