# AgentMessage

Active contributors: Mario Zechner, kt, Zachary BENSALEM

## Definition

`AgentMessage` is the engine's conversation unit. It is declared in
`packages/agent/src/types.ts`:

```ts
export type AgentMessage = Message | CustomAgentMessages[keyof CustomAgentMessages];
```

`Message` comes from `packages/ai/src/types.ts` and is a three-role union:

| Role | Shape | Content parts |
| --- | --- | --- |
| `UserMessage` | `role: "user"`, `content`, `timestamp` | string or `TextContent \| ImageContent` |
| `AssistantMessage` | `role: "assistant"`, `api`, `provider`, `model`, `usage`, `stopReason`, `errorMessage?`, `timestamp` | `TextContent`, `ThinkingContent`, or `ToolCall` (`{id, name, arguments}`) |
| `ToolResultMessage` | `role: "toolResult"`, `toolCallId`, `toolName`, `isError`, `details?`, `timestamp` | `TextContent \| ImageContent` |

The second branch is upstream's extension point:
`CustomAgentMessages` is an interface meant for declaration merging.
`packages/coding-agent/src/core/messages.ts` uses it to add four engine roles —
`bashExecution` (the `!` command), `custom` (extension-injected messages),
`branchSummary`, and `compactionSummary` — so tooling can treat them as
first-class messages while the model-facing context code handles each role
explicitly.

## JSONL transcript serialization

Persistence is line-oriented entries, not raw messages.
`packages/coding-agent/src/core/session-manager.ts` wraps every message in a
`SessionEntry` envelope (`type: "message"`, plus `id`, `parentId`,
`timestamp`) alongside non-message entries — `compaction`, `branch_summary`,
`thinking_level_change`, `model_change`, `child_usage_attributed`,
`label`, `session_state`, and more. One session is one `<sessionId>.jsonl`
file under the sessions dir; resume replays the entry chain,
`buildSessionContext()` rebuilds the linear message list (summary-first after
a compaction, with `retainedMessageCount` marking the presentation boundary),
and forks create sibling chains via `parentId`. See
[sessions-and-branching](features--sessions-and-branching).

Because custom roles ride the same `message` entries, a transcript round-trips
every `AgentMessage` variant losslessly.

## Mapping to UI messages

The web adapter never ships `AgentMessage`s to the browser; it projects them.

- **Live**: `AgentSession.subscribe()` events flow through
  `web/server/src/event-mapper.ts`. Assistant deltas become `{type:"delta"}`
  frames; tool calls become `tool-*` parts (see below); user messages become
  `{type:"message"}` frames. Detailed `ThinkingContent` is deliberately
  dropped — Fleet's transcript carries only sanitized reasoning presentations.
- **Hydration**: `toChatMessagesFromAgentMessages(messages, sessionId)` in
  `event-mapper.ts` converts a transcript into `ChatMessage[]`. Rules worth
  knowing:
  - ids are positional (`${sessionId}-m${index}`);
  - an assistant `toolCall` block becomes a part with
    `type: tool-${PascalCase(name)}`, `state: "output-available"`, and its
    `arguments` as `input`;
  - each following `toolResult` message is *joined back* into that part by
    `toolCallId` (state flips to `"output-error"` when `isError`), or becomes
    a standalone assistant message if no call matches;
  - unknown/future roles hydrate as empty assistant messages instead of
    throwing.
- The result is consumed by `web/server/src/prime-bridge.ts`
  (`getMessages()` → `/session` responses) and validated against the Zod
  schema in `web/protocol/src/schemas/chat.ts`.

## Who consumes it where

| Surface | Path | Use |
| --- | --- | --- |
| TUI | `packages/coding-agent/src/modes/interactive/components/conversation-components.ts` | renders transcript rows from `AgentMessage[]` |
| RPC / daemon | `packages/coding-agent/src/modes/rpc/rpc-types.ts` (`get_messages`, `observe`) | ships `AgentMessage[]` to CLI clients |
| Web server | `web/server/src/event-mapper.ts`, `web/server/src/prime-bridge.ts` | projection + hydration described above |
| Kernel bridge | `packages/coding-agent/src/core/kernel/index.ts` | late `agent_message` displays emitted by kernel skills surface as `KernelSentAgentMessage` |
| Browser | `web/app/src/lib/pi/chat-stream-state.ts` | folds frames into `ChatMessage`s; never sees this type directly |

## Invariants

- `AssistantMessage.content` may contain thinking blocks; adapters must not
  leak them (see `stripLegacyThinkingParts` on the web side).
- Tool call/result pairing is keyed by `toolCallId`; the mapper tolerates
  results arriving without their call (standalone card) but never drops them.
- Custom roles are additive: any new upstream role must keep the mapper's
  default branch silent-but-safe so older web builds degrade gracefully.

Related: [ChatStreamEvent](primitives--chat-stream-event),
[coding-agent index](packages--coding-agent).
