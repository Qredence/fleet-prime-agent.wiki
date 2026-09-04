# API

Fleet exposes two local interfaces with different owners:

- [Web API](api--web-api) is the browser-facing HTTP surface. TanStack Start
  route files under `web/app/src/routes/api/` delegate to handlers exported by
  `web/server/src/index.ts`. Turns use NDJSON and session events use SSE.
- [Daemon protocol](api--daemon-protocol) is the local socket protocol between
  `web/server` and the pinned Prime Agent daemon. It is an upstream contract,
  not a Fleet-owned public API.

Use the [web API](api--web-api) page when changing browser features, routes, or
stream handling. Use the [daemon protocol](api--daemon-protocol) page when
debugging daemon startup, session workers, or a runtime-pin upgrade. The two
interfaces meet in `web/server/src/prime-bridge.ts`; browser frames use the
shared [chat stream event](primitives--chat-stream-event) vocabulary.
