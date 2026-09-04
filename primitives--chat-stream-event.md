# Chat stream event

Active contributors: Zachary BENSALEM

## Purpose

`ChatStreamEvent` in `web/protocol/src/chat-protocol.ts` is the common frame
vocabulary for Fleet's active-turn NDJSON and session SSE channels. The
schemas in `web/protocol/src/schemas/chat.ts` validate the structural frame
families.

## Frame families

| Family | Examples | Consumer |
| --- | --- | --- |
| Turn lifecycle | `start`, `delta`, `message`, `tool`, `payload`, `done`, `error` | `web/app/src/lib/pi/chat-stream-state.ts` |
| Activity | `state`, `queue`, `plan`, `compaction`, `retry` | Chat status, composer, and plan UI |
| Presentation | `presentation`, `rlm`, `reasoning` | Session insights, artifacts, and activity |
| Hydration | `session_snapshot` | Root and subagent session load |
| Compatibility | `thinking` | Ignored by the browser to protect reasoning privacy |
| Connection | `connected` | SSE bootstrap metadata and cursor state |

`FleetAdapterCapabilities` advertises `reasoning-summary-v1`. Clients may use
controlled reasoning summaries only when that capability is present.

## Data flow

```mermaid
graph LR
    Runtime["AgentConnection events"] --> Mapper["web/server event mapper"]
    Mapper --> Frames["ChatStreamEvent"]
    Frames --> NDJSON["POST /api/chat"]
    Frames --> SSE["GET /api/chat/events"]
    NDJSON --> Reducer["applyChatStreamEvent"]
    SSE --> Reducer
    Reducer --> Messages["ChatMessage snapshot"]
```

The active response is authoritative for its submitted turn. SSE can replay
only retained in-memory frames for the stream generation. A `resync-required`
state tells the browser to hydrate the session instead of guessing missing
events.

## Validation and privacy

The server parses incoming requests with Zod. The client parses low-frequency
structural stream frames with `ChatStreamEventSchema`; high-frequency deltas
use the fast path in `web/app/src/lib/pi/chat-fetch.ts`. The reducer drops
legacy raw thinking events and gates presentation updates by revision.

The event union is a browser-safe projection. Runtime-only callbacks, handles,
and detailed hidden reasoning do not belong in it. Sensitive payload keys are
sanitized before mapping.

## Entry points for modification

Add a frame type in `web/protocol/src/chat-protocol.ts` and
`web/protocol/src/schemas/chat.ts`, map it in
`web/server/src/event-mapper.ts`, and add reducer/transport tests in the server
and app packages. Decide whether the frame belongs in NDJSON, SSE, or both
before implementing it.

## Key source files

| File | Purpose |
| --- | --- |
| `web/protocol/src/chat-protocol.ts` | Event union and capabilities |
| `web/protocol/src/schemas/chat.ts` | Zod event schemas |
| `web/server/src/event-mapper.ts` | Runtime event mapping |
| `web/server/src/handlers/chat.ts` | NDJSON delivery |
| `web/server/src/handlers/chat-events.ts` | SSE delivery and replay |
| `web/app/src/lib/pi/chat-fetch.ts` | Frame parsing |
| `web/app/src/lib/pi/chat-stream-state.ts` | State reducer |
| `docs/reference/adapter-contract.md` | Durable semantics |

See [streaming chat](features--streaming-chat).
