# AI overview

Active contributors: Mario Zechner, kt, Markus Ylisiurunen

`packages/ai` (npm name `@earendil-works/pi-ai`) is the unified LLM layer: one `Context` shape in, one `AssistantMessageEventStream` out, regardless of which provider answers. Providers are adapters registered against a small registry keyed by API flavor; models are static metadata from a generated catalog.

## Purpose

- Normalize ~30 providers behind two call shapes — full-fidelity `stream()`/`complete()` and simplified `streamSimple()`/`completeSimple()` where reasoning is just a `ThinkingLevel`.
- Keep streaming semantics identical across providers: every failure becomes an assistant message with `stopReason` `"error"` or `"aborted"`, never an exception after invocation.
- Ship a generated, versioned model catalog (`packages/ai/src/models.generated.ts`) with pricing and capability metadata.

## Directory layout

```
packages/ai/
├── src/
│   ├── index.ts              # Public exports
│   ├── types.ts              # Model, Context, Message, AssistantMessageEvent, StreamFunction, compat types
│   ├── stream.ts             # stream / complete / streamSimple entry points
│   ├── api-registry.ts       # registerApiProvider / getApiProvider keyed by api id
│   ├── models.ts             # getModel/getModels over the generated catalog, cost + thinking helpers
│   ├── models.generated.ts   # Auto-generated catalog (do not edit)
│   ├── env-api-keys.ts       # Per-provider env var lookup (browser-safe lazy node imports)
│   ├── cache-pricing.ts      # Anthropic-style cache write costs
│   ├── providers/            # One adapter per wire protocol
│   └── utils/                # EventStream, validation, overflow, oauth/, diagnostics
├── scripts/generate-models.ts
└── package.json              # SDK deps: openai, @anthropic-ai/sdk, @google/genai, @mistralai/mistralai, @aws-sdk/client-bedrock-runtime
```

## Key abstractions

| Type | File | Role |
| --- | --- | --- |
| `Model<TApi>` | `packages/ai/src/types.ts` | Static metadata: `id`, `api`, `provider`, `baseUrl`, `reasoning`, `thinkingLevelMap`, `input` modalities, per-Mtoken `cost`, `contextWindow`, `maxTokens`, optional `headers` and `compat` overrides |
| `Context` | `packages/ai/src/types.ts` | `{ systemPrompt?, messages: Message[], tools? }` — the universal request shape |
| `AssistantMessageEvent` | `packages/ai/src/types.ts` | `start`, `text_*`, `thinking_*`, `toolcall_*`, terminal `done`/`error`; each delta carries the current `partial` message |
| `StreamFunction<TApi, TOptions>` | `packages/ai/src/types.ts` | `(model, context, options?) => AssistantMessageEventStream`; contract says failures are encoded in the stream |
| `registerApiProvider` | `packages/ai/src/api-registry.ts` | Maps an api id (`"openai-responses"`, `"anthropic-messages"`, ...) to stream functions; custom registrations can carry a `sourceId` for later removal |
| `getEnvApiKey(provider)` | `packages/ai/src/env-api-keys.ts` | Resolves each provider's env vars (`OPENAI_API_KEY`, `COPILOT_GITHUB_TOKEN`, ...); ambient credentials report as `<authenticated>` |

## How it works

1. A `Model` carries its `api` string. Calling `streamSimple(model, context, options)` in `packages/ai/src/stream.ts` looks the api up in the registry created at import time by `packages/ai/src/providers/register-builtins.ts`.
2. Built-ins register lazily: `createLazyStream` wraps dynamic imports so heavy SDKs (`@aws-sdk/client-bedrock-runtime`, `@google/genai`) load only on first use. A failed lazy import surfaces as an error event with a synthetic error assistant message.
3. The adapter converts `Message[]` to its wire format (via `transformMessages`), builds request params, calls the vendor SDK, and translates chunks into `AssistantMessageEvent`s pushed onto an `AssistantMessageEventStream` (an async-iterable queue in `packages/ai/src/utils/event-stream.ts` with a `result(): Promise<AssistantMessage>`).
4. Usage/cost accounting is filled into the final message; helpers in `packages/ai/src/models.ts` compute costs (`calculateCost`) and clamp requested thinking levels to what the model supports (`clampThinkingLevel`, driven by `thinkingLevelMap`).

### Registering a custom OpenAI-compatible provider

Two levels:

- **New api flavor**: implement `stream`/`streamSimple` and call `registerApiProvider({api, stream, streamSimple}, sourceId)`. This is exactly what the faux test provider does.
- **Existing OpenAI-compatible endpoint** (the common case): no code needed. Define a model whose `api` is `"openai-completions"` or `"openai-responses"` with your `baseUrl`. The completions adapter auto-detects quirks from the URL/provider via `detectCompat` and lets a `compat` object override anything. In Fleet Prime this is done declaratively through coding-agent's `ModelRegistry.registerProvider()` (see [Models](packages--ai--models)), which calls `registerApiProvider` when the config supplies a custom `streamSimple`.

## Streaming semantics

- Every adapter pushes `start` before deltas and terminates with exactly one of `done` or `error`.
- `error` events carry a fully-formed assistant message (`stopReason`, `errorMessage`, usage so far) so callers can persist failed turns uniformly.
- `AbortSignal` handling is adapter-side; aborted requests end as `stopReason: "aborted"`.
- `onPayload` lets hosts inspect or replace the outgoing request body; `onResponse` observes status/headers before the body streams.

## Integration points

- **`packages/agent`** consumes `streamSimple` as its default `StreamFn`.
- **`packages/coding-agent`** owns credential resolution and model selection on top (see [Models](packages--ai--models)); extensions get access through bundled module re-exports.
- **Web stack**: never imports `@earendil-works/*` directly; provider catalogs reach the browser through `web/server` handlers mapped from the engine's registry.

## Key source files

| File | Purpose |
| --- | --- |
| `packages/ai/src/types.ts` | Every shared type including compat option interfaces |
| `packages/ai/src/stream.ts` | Public entry points, triggers builtin registration |
| `packages/ai/src/api-registry.ts` | Global api-id-to-stream-function map |
| `packages/ai/src/providers/register-builtins.ts` | Lazy registration of all nine built-in apis |
| `packages/ai/src/providers/transform-messages.ts` | Shared pre-flight message normalization |
| `packages/ai/src/env-api-keys.ts` | Provider env-var table and ambient credential detection |

## Related pages

- [Providers](packages--ai--providers) — adapter differences, auth headers, thinking support, faux
- [Models](packages--ai--models) — catalog generation and the coding-agent registry
- [Providers and models](features--providers-and-models) — user-facing management
