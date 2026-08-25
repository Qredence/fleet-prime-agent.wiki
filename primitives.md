# Primitives

Active contributors: Zachary BENSALEM, kt, Mario Zechner

Primitives are the small types that appear in three or more subsystems and
therefore pin the seams of the whole product: the engine's message type, the
web protocol's frame union. Change one and the TUI transcript, the RPC/daemon
surface, the adapter in `web/server`, the browser reducer in
`web/app/src/lib/pi/chat-stream-state.ts`, and persisted transcripts all move
together.

| Primitive | Definition | One-liner |
| --- | --- | --- |
| [AgentMessage](primitives--agent-message) | `packages/agent/src/types.ts` (`Message \| CustomAgentMessages[...]`) | The engine conversation unit — user / assistant / toolResult plus custom roles — flowing TUI → RPC → web and persisting to JSONL transcripts. |
| [ChatStreamEvent](primitives--chat-stream-event) | `web/protocol/src/chat-protocol.ts` | The browser-facing frame union produced by `web/server/src/event-mapper.ts`; consumed by the chat reducer and replayed over SSE. |

## How they relate

`AgentMessage` is the durable, engine-side truth (transcripts on disk,
`buildSessionContext()`). `ChatStreamEvent` is its ephemeral projection onto
the wire: `web/server/src/event-mapper.ts` maps engine events into frames, the
browser folds frames back into `ChatMessage`s for rendering, and hydration
re-derives messages from `AgentMessage`s when a session is loaded cold.
The mapping rules live in each page; session-level behavior is in
[sessions-and-branching](features--sessions-and-branching), streaming
behavior in [streaming-chat](features--streaming-chat).
