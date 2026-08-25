# Providers

Active contributors: Mario Zechner, kt, Markus Ylisiurunen

Each adapter in `packages/ai/src/providers/` speaks one wire protocol and registers under an api id in `packages/ai/src/api-registry.ts`. This page covers how the adapters differ, how auth headers are assembled, what `transform-messages.ts` fixes before every call, reasoning/thinking support, and the faux provider used by tests.

## Directory layout

```
packages/ai/src/providers/
├── register-builtins.ts        # Lazy registration of all built-in apis
├── transform-messages.ts       # Shared message normalization (see below)
├── simple-options.ts           # buildBaseOptions, thinking budget math
├── anthropic.ts                # api: anthropic-messages
├── openai-responses.ts         # api: openai-responses
├── openai-responses-shared.ts  # Shared Responses conversion + stream processing
├── openai-codex-responses.ts   # api: openai-codex-responses (ChatGPT backend, SSE or WebSocket)
├── azure-openai-responses.ts   # api: azure-openai-responses (deployment mapping)
├── openai-completions.ts       # api: openai-completions (the OpenAI-compatible workhorse)
├── google.ts / google-vertex.ts / google-shared.ts
├── amazon-bedrock.ts           # api: bedrock-converse-stream
├── mistral.ts                  # api: mistral-conversations
├── cloudflare.ts               # Workers AI + AI Gateway base URLs and {VAR} substitution
├── github-copilot-headers.ts   # Dynamic Copilot request headers
└── faux.ts                     # Scriptable test provider
```

## Responses API vs Completions API adapters

Both speak to OpenAI-family endpoints but differ substantially:

| Aspect | `openai-completions` (`openai-completions.ts`) | `openai-responses` (`openai-responses.ts`) |
| --- | --- | --- |
| Wire format | `/chat/completions`: flat message list | `/responses`: typed input items with stateful semantics |
| Reasoning param | Per-provider formats via compat `thinkingFormat`: `reasoning_effort`, OpenRouter `reasoning: {effort}`, DeepSeek `thinking: {type}` plus `reasoning_effort`, z.ai/Qwen `enable_thinking` (top-level or via `chat_template_kwargs`) | Native `reasoning: { effort, summary }`; encrypted reasoning replayed via `include: ["reasoning.encrypted_content"]`; `store: false` always |
| Max tokens field | Compat-selected `max_completion_tokens` vs legacy `max_tokens` | `max_output_tokens` |
| Caching | Optional Anthropic-style `cache_control` markers (`cacheControlFormat: "anthropic"`), session-affinity headers opt-in (`sendSessionAffinityHeaders`) | `prompt_cache_key` from `sessionId`, optional `prompt_cache_retention: "24h"`, `session_id` header gated by `compat.sendSessionIdHeader` |
| Quirk handling | `detectCompat()` inspects provider/baseUrl (z.ai, Moonshot, DeepSeek, Grok, Cloudflare, Prime Inference, ...) and defaults ~16 flags; a model-level `compat` object overrides any of them | Only two flags (`OpenAIResponsesCompat.sendSessionIdHeader`, `supportsLongCacheRetention`) |

The Codex variant (`openai-codex-responses.ts`) targets ChatGPT's backend with OAuth-style tokens and prefers a WebSocket transport, falling back to SSE per session. The Azure variant wraps the same shared Responses machinery (`openai-responses-shared.ts`) with deployment-name resolution from options or `AZURE_OPENAI_DEPLOYMENT_NAME_MAP`.

Google ships two adapters over one shared helper (`google-shared.ts`): Generative AI and Vertex, with per-model thinking budgets (`getGoogleThinkingBudget`) for 2.5-series models. Bedrock uses the Converse Stream API through the AWS SDK.

## Auth header handling

Auth is per-provider branching at client construction time; there is no global credential layer inside this package — callers either pass `options.apiKey` or rely on `getEnvApiKey(provider)`:

- **Anthropic** (`anthropic.ts`): four client shapes — standard `x-api-key`; OAuth tokens detected by `isOAuthToken()` switch to `authToken` plus `anthropic-beta: claude-code-20250219,oauth-2025-04-20` and Claude Code user-agent headers; GitHub Copilot sends the Copilot token as bearer; Cloudflare AI Gateway nulls both key headers and puts the key in `cf-aig-authorization`. Beta features ride `anthropic-beta` headers throughout.
- **GitHub Copilot dynamic headers** (`github-copilot-headers.ts`): `X-Initiator: user|agent` inferred from the last message role, `Openai-Intent: conversation-edits`, and `Copilot-Vision-Request: true` when images are present.
- **Cloudflare** (`cloudflare.ts`): base URLs contain `{CLOUDFLARE_ACCOUNT_ID}` / `{CLOUDFLARE_GATEWAY_ID}` placeholders substituted from env by `resolveCloudflareBaseUrl()`.
- **Model-level static headers**: generated catalog entries carry `headers` (Copilot editor impersonation, Kimi CLI user-agent) merged into every client.
- **Bedrock/Vertex** skip API keys entirely: ambient AWS profiles or Google ADC credentials make `getEnvApiKey` return `<authenticated>` and SDKs handle signing.

## Message transformation quirks

Every adapter calls `transformMessages(messages, model, normalizeToolCallId?)` from `packages/ai/src/providers/transform-messages.ts` before conversion. It handles cross-provider history that no single API tolerates:

- **Non-vision downgrade**: if `model.input` lacks `"image"`, image blocks become text placeholders (`"(image omitted: model does not support images)"`).
- **Tool-call ID normalization**: OpenAI Responses IDs exceed Anthropic's 64-char charset limit; a per-provider `normalizeToolCallId` rewrites assistant tool calls and their paired results consistently via an ID map.
- **Thinking blocks**: kept only when replaying on the same model; redacted (opaque) blocks are dropped cross-model; plain thinking becomes text for other models; signed empty blocks survive for OpenAI encrypted-reasoning replay.
- **Thought signatures**: Google's `thoughtSignature` is stripped when switching models.
- **Synthetic tool results**: dangling tool calls (from aborted turns) get error placeholder results so APIs never see unanswered calls.
- **Errored turns dropped**: assistant messages with `stopReason` `error`/`aborted` are removed entirely — replaying partial content triggers upstream errors like "reasoning without following item".

Per-adapter quirks live behind compat flags: DeepSeek requires `reasoning_content` on replayed assistant messages; some providers need `name` on tool results or an assistant message after tool results before a user turn.

## Reasoning and thinking support

The unified surface is `ThinkingLevel` (`off|minimal|low|medium|high|xhigh|max`) on `streamSimple`. Generated models carry `thinkingLevelMap` translating these to provider values, where `null` marks unsupported levels; `clampThinkingLevel` in `packages/ai/src/models.ts` picks the nearest supported level. Budget-based providers get token budgets from `adjustMaxTokensForThinking` (`simple-options.ts`, defaults 1024–16384 by level); Anthropic toggles temperature off when extended thinking is active; Google maps budgets per model family.

## The faux provider

`faux.ts` powers tests without network access. `registerFauxProvider(options)` returns a handle with `setResponses([...])` / `appendResponses([...])`, `state.callCount`, `getModel()`, and `unregister()`. Key properties:

- Registers under its own random api id via `registerApiProvider(..., sourceId)` so parallel tests never collide and cleanup is precise (`unregisterApiProviders`).
- Queued steps are either fixed `AssistantMessage`s or factory functions receiving `(context, options, state, model)` for context-dependent scripting.
- Streams realistically: chunks text/thinking/tool-call JSON at simulated token rates honoring `tokensPerSecond`, emits the full event protocol including aborts, and estimates usage with a per-session prompt-cache simulation (common-prefix cacheRead/cacheWrite) so caching logic can be tested deterministically.
- Used heavily by `packages/coding-agent/test/suite/` via the harness's faux setup.

## Integration points

- Registration lifecycle: coding-agent's `ModelRegistry.refresh()` calls `resetApiProviders()` then re-registers dynamic providers — see [Models](packages--ai--models).
- Extension authors reach raw adapters through the `@earendil-works/pi-ai/*` subpath exports listed in `packages/ai/package.json` (e.g. `./anthropic`, `./openai-completions`).

## Key source files

| File | Purpose |
| --- | --- |
| `packages/ai/src/providers/register-builtins.ts` | Lazy builtin registry, reset semantics |
| `packages/ai/src/providers/openai-completions.ts` | Completions adapter with URL-based compat detection |
| `packages/ai/src/providers/openai-responses.ts` + `openai-responses-shared.ts` | Responses adapter family |
| `packages/ai/src/providers/transform-messages.ts` | Cross-provider history normalization |
| `packages/ai/src/providers/faux.ts` | Deterministic test provider |
| `packages/ai/src/types.ts` | Compat option interfaces (`OpenAICompletionsCompat`, ... ) |

## Related pages

- [AI overview](packages--ai)
- [Models](packages--ai--models) — who sets `compat` in practice
- [Providers and models](features--providers-and-models) — user-facing flows
