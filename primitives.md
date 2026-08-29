# Primitives

Active contributors: Zachary BENSALEM

Foundational domain types that appear across the protocol package, the adapter
server, and the browser UI. These are the shapes every higher-level feature is
built on: the frames that cross the HTTP wire, and the durable session state
that panels and done frames carry around.

The type definitions live in `web/protocol/src`. The server
(`web/server/src/event-mapper.ts`, `web/server/src/prime-bridge.ts`) produces
them; the browser (`web/app/src/lib/pi`, `web/design/src`) consumes them. The
browser never imports `prime-agent` directly, so these primitives are the only
shared vocabulary between the two sides.

| Page | Summary |
| --- | --- |
| [ChatStreamEvent](primitives--chat-stream-event) | The discriminated union of wire frames streamed over NDJSON turns and the SSE replay channel, plus the `ChatMessage`/`ChatMessagePart` model and zod validation. |
| [Session presentation](primitives--session-presentation) | The `PrimeAgentSessionPresentation` type family: user Bash runs, RLM trees, refinements, goals, and artifact runs, persisted to `presentation.json`. |

## Related pages

- [Web protocol package](packages--web-protocol) for the package that owns these types
- [Web API](api--web-api) for the endpoints that emit and accept them
- [Streaming chat](features--streaming-chat) for the browser-side transport and reducer
- [Session presentation UX](features--session-presentation) for how the panels render this state
