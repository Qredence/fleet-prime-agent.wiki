# Agent core

Active contributors: Mario Zechner, kt, Kevin Thomas

`packages/agent` (npm name `@earendil-works/pi-agent-core`) holds the minimal agentic loop: stream an assistant response, execute its tool calls, repeat until the model stops producing tool calls, then drain queued messages. It has no tools, no prompts, and no I/O of its own — everything is injected as functions.

## Purpose

- One small loop that any host can drive: the coding agent CLI, extensions, side questions, and RLM child agents all instantiate `Agent`.
- Streaming-first: partial assistant messages are visible to listeners while tokens arrive.
- Host-owned policy: context pruning, auth, stopping rules, and message queues are callbacks, not framework features.

## Directory layout

```
packages/agent/
├── src/
│   ├── agent-loop.ts   # The turn engine (runAgentLoop, runAgentLoopContinue)
│   ├── agent.ts        # Agent class: state, queues, event fan-out
│   ├── proxy.ts        # streamProxy(): stream through a server-side proxy
│   ├── types.ts        # AgentLoopConfig, AgentState, AgentEvent, AgentTool
│   └── index.ts        # Re-exports all four modules
├── test/
└── package.json        # Depends only on @earendil-works/pi-ai + typebox
```

## Key abstractions

| Type | File | Role |
| --- | --- | --- |
| `Agent` | `packages/agent/src/agent.ts` | Stateful wrapper: `prompt()`, `steer()`, `followUp()`, `continue()`, `abort()`, `subscribe()` |
| `agentLoop()` / `agentLoopContinue()` | `packages/agent/src/agent-loop.ts` | Stateless entry points returning an `EventStream<AgentEvent, AgentMessage[]>` |
| `AgentLoopConfig` | `packages/agent/src/types.ts` | Model plus every hook: `convertToLlm`, `transformContext`, `getApiKey`, stop/continuation hooks, tool hooks |
| `StreamFn` | `packages/agent/src/types.ts` | Pluggable LLM call; defaults to `streamSimple` from `@earendil-works/pi-ai` |
| `AgentTool<TParameters, TDetails>` | `packages/agent/src/types.ts` | Name, description, TypeBox schema, `execute(toolCallId, params, signal, onUpdate)`, optional `prepareArguments` and per-tool `executionMode` |
| `AgentMessage` | `packages/agent/src/types.ts` | `Message` (user/assistant/toolResult) extended via declaration merging (`CustomAgentMessages`) so hosts can add custom roles |
| `AgentEvent` | `packages/agent/src/types.ts` | `agent_start/end`, `turn_start/end`, `message_start/update/end`, `tool_execution_start/update/end` |

## How it works

### Turn cycle

`runAgentLoop()` in `packages/agent/src/agent-loop.ts` appends the prompt to a context copy and enters `runLoop()`. Each iteration:

1. Emit `message_start/update/end` for any pending steering/follow-up messages drained from queues.
2. Call `streamAssistantResponse()`: apply `transformContext`, then `convertToLlm` (AgentMessages become provider-compatible `Message[]`; UI-only roles are dropped), resolve an API key via `getApiKey(provider)`, and invoke the `StreamFn`. Stream events (`text_delta`, `thinking_delta`, `toolcall_*`) mutate the in-place partial assistant message in `context.messages` and are re-emitted as `message_update`.
3. If the final message has `stopReason` `error` or `aborted`, emit `turn_end` and `agent_end` and stop.
4. Execute tool calls (below), append `toolResult` messages.
5. Check `shouldStopAfterTurn`, then poll steering. With no tool calls and empty queues, check `shouldStopBeforeTurn`, then follow-up messages, then `getContinuationMessages(lastTurn)`. Any of these returning messages starts another outer turn; otherwise the loop ends with `agent_end`.

Aborts are handled with explicit `raceWithAbort` wrappers rather than relying on thrown `AbortError`s everywhere; an aborted stream still produces a well-formed assistant message (`stopReason: "aborted"`) so transcripts stay consistent.

### Tool execution

For each assistant message's `toolCall` blocks:

1. **Prepare** — look up the tool by name (missing tools get an error result), run `prepareArguments` if defined, validate against the TypeBox schema with `validateToolArguments` from `@earendil-works/pi-ai`, then call `beforeToolCall` which may `{ block: true }` the call.
2. **Execute** — `tool.execute(...)` runs under the abort signal with an `onUpdate` callback feeding `tool_execution_update` events.
3. **Finalize** — `afterToolCall` may replace fields of the result (no deep merge). Errors become error tool results, never exceptions.

Execution mode comes from `config.toolExecution` (default `"parallel"`): parallel mode preflights calls sequentially, runs allowed tools concurrently, emits `tool_execution_end` in completion order, then appends tool-result messages in assistant source order. A tool with `executionMode: "sequential"` forces sequential handling for its whole batch. If every finalized result sets `terminate: true`, the loop stops after the batch.

### The Agent wrapper

`packages/agent/src/agent.ts` adds lifecycle around the loop: mutable state (`systemPrompt`, `model`, `thinkingLevel`, `tools`, `messages`, `isStreaming`, `pendingToolCalls`), steering/follow-up queues (`PendingMessageQueue`, mode `"one-at-a-time"` or `"all"`), single-active-run enforcement, abort controller exposure via `signal`, and listener fan-out — listener promises are awaited in subscription order and included in run settlement, so the agent is idle only after `agent_end` listeners finish.

### Proxy streaming

`streamProxy()` in `packages/agent/src/proxy.ts` is an alternative `StreamFn` for browser-style hosts: it POSTs `{model, context, options}` to `${proxyUrl}/api/stream` with a bearer token and reconstructs full `AssistantMessageEvent`s client-side from compact SSE frames (the server strips partial payloads to save bandwidth).

## Integration points

- **`packages/coding-agent`** builds on this directly: `createAgentSession()` in `packages/coding-agent/src/core/sdk.ts` constructs `new Agent({...})` with:
  - `convertToLlm`: `convertToLlm` from `packages/coding-agent/src/core/messages.ts` flattens custom roles (`branchSummary`, `compactionSummary`, bash-execution records, RLM notices) into user text or drops them, honoring the `blockImages` setting.
  - `streamFn`: resolves credentials with `modelRegistry.getApiKeyAndHeaders(model)` then calls `@earendil-works/pi-ai`'s `streamSimple` with provider retry settings merged in.
  - `onPayload` / `onResponse`: forward to extension handlers `before_provider_request` / `after_provider_response`.
  - `beforeToolCall` / `afterToolCall`: extension confirmation dialogs and result rewriting.
  - `getContinuationMessages`: autonomous/goal continuation policies.
- **`AgentSession`** (`packages/coding-agent/src/core/agent-session.ts`) owns one `Agent`, subscribes via `this.agent.subscribe(...)`, and translates raw `AgentEvent`s into richer session events for both the TUI and the web adapter.
- **Web stack**: `web/server` consumes `AgentSession` output only; it never touches `packages/agent` types itself.

## Key source files

| File | Purpose |
| --- | --- |
| `packages/agent/src/agent-loop.ts` | Turn engine, streaming glue, tool prepare/execute/finalize pipeline |
| `packages/agent/src/agent.ts` | `Agent` class: state, queues, subscribe/prompt/abort lifecycle |
| `packages/agent/src/types.ts` | All public interfaces and documented contracts for hooks |
| `packages/agent/src/proxy.ts` | `streamProxy` SSE client with client-side partial reconstruction |
| `packages/coding-agent/src/core/sdk.ts` | Reference wiring of every hook by the main consumer |

## Related pages

- [AI overview](packages--ai) — what sits behind `StreamFn`
- [Coding agent](packages--coding-agent) — the primary consumer
- [Architecture](overview--architecture) — where the loop sits in the stack
