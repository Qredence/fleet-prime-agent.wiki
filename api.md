# API

Fleet has exactly two network interfaces, and they face opposite directions:

- **The local web API** — the HTTP surface the browser talks to. TanStack Start file routes under `web/app/src/routes/api/` mount handler functions exported from `web/server/src/index.ts`; the turn stream is NDJSON and the event channel is SSE. This is the interface every feature and test interacts with. Read: [web API](api--web-api).
- **The upstream daemon protocol** — how `web/server` talks to the Prime Agent engine daemon over a local socket: identity handshake, session create/list/kill/delete, streaming prompts, and extension UI dialogs. This protocol is owned by the pinned upstream runtime, not by Fleet. Read: [daemon protocol](api--daemon-protocol).

Which to read:

- Building or changing anything the browser does (panels, chat, settings, projects) → [web API](api--web-api) first; route files and `web/server/src/handlers/` are the code.
- Debugging "daemon is not connected", session workers that fail to spawn, or upgrading `PRIME_AGENT_RUNTIME.json` → [daemon protocol](api--daemon-protocol) first; the code lives in `web/server/src/daemon-runtime.ts` and `web/server/src/prime-bridge.ts`.
- The two meet in the bridge: `web/server/src/prime-bridge.ts` is the only component that speaks the daemon protocol and the only source of the frames the web API streams. The frame format itself is the [chat stream event](primitives--chat-stream-event) primitive.
