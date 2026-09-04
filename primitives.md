# Primitives

Active contributors: Zachary BENSALEM

These primitives are the shared browser-facing concepts that appear across
the server adapter, app state, and design system.

| Primitive | Definition |
| --- | --- |
| [Chat stream event](primitives--chat-stream-event) | Frame union for active turns, session pushes, replay, and snapshots |
| [Session presentation](primitives--session-presentation) | Revisioned Fleet-owned session and artifact projection |
| [Chat message](packages--web-protocol) | Message/part types in `web/protocol/src/chat-types.ts` |

The protocol package owns the source definitions. Feature pages explain the
runtime flows that produce and consume them.
