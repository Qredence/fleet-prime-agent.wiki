# Primitives

A "primitive" page documents one self-contained unit of the system that every contributor must understand before touching the code around it. Unlike a package page (which surveys a directory) or a feature page (which explains user-visible behavior), a primitive page pins down a single type or record exactly: its definition, its lifecycle from creation to terminal state, who produces it, who consumes it, and the invariants that other code silently relies on. Breaking a primitive's invariants usually does not fail a type check — it fails at runtime in a different process, which is why each page lists them explicitly.

Fleet has two primitives at this level:

- [Chat stream event](primitives--chat-stream-event) — the `ChatStreamEvent` union, every frame that crosses the wire between the web server and the browser (NDJSON turn stream and SSE replay alike).
- [Session presentation](primitives--session-presentation) — `PrimeAgentSessionPresentation`, the revisioned server-owned record that makes session insights, artifacts, and plan state survive reloads.

Both are defined in `web/protocol/src/chat-protocol.ts` and validated by the Zod schemas re-exported from `web/protocol/src/chat-protocol.zod.ts`. If you change either, run `pnpm run check` from the repo root and update both the server emitters (`web/server/src/`) and the client reducers (`web/app/src/lib/pi/`) in the same change.
