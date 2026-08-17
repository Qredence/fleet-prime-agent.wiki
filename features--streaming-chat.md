# Streaming chat

Agent turns stream over NDJSON (`ChatStreamEvent` events: `start`, `delta`, `tool`, `thinking`, `plan`, `state`, `queue`, `compaction`, `retry`, `done`, `error`). The adapter (`web/server/src/event-mapper.ts`) maps agent events to NDJSON/SSE. No inline/dynamic imports; errors encoded in stream (`done` or `error` events) not thrown. Partial assistant messages (`streamingMessage`) emit via `message_update` during streaming.

Related: [Features index](features), [Tool cards](features--tool-cards)
