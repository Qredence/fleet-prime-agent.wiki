# API

Active contributors: Zachary BENSALEM

Fleet exposes one HTTP API under `/api`. It is mounted as TanStack Start server
routes in `web/app/src/routes/api/**`, and every route delegates 1:1 to a
handler function in `web/server/src/handlers/**`. The route files are thin
wrappers: they import a `handle*` function from `@prime-agent/web-server` and
pass the incoming `Request` through unchanged. All request parsing, bridge
calls, and response shaping happen in the handler layer.

## Transport styles

- **NDJSON-over-POST** for turns. `POST /api/chat` streams one turn as
  newline-delimited JSON `ChatStreamEvent` frames
  (`Content-Type: application/x-ndjson`), starting with a `start` frame and
  ending with `done` or `error`.
- **SSE** for out-of-turn pushes. `GET /api/chat/events?sessionId=` is a
  `text/event-stream` channel with ring-buffer replay keyed on `Last-Event-ID`.
  It carries dialogs, state signals, and presentation updates that arrive while
  no turn request is open.
- **Plain JSON** for everything else: sessions, models, settings, providers,
  resources, commands, projects, workspace inspection, health. Error responses
  are JSON `{ message: string }` produced by `wrapApiHandler`, with local
  filesystem paths redacted by `safeErrorMessage`.

## Authentication

None. Fleet is a loopback-only single-user tool; the production launcher binds
to `127.0.0.1` and validates the `Origin` header, and the dev server runs on
localhost. There are no tokens, sessions, or multi-user identities. See
[Security](security) for the rationale and the adjacent protections
(attachment size caps, OpenUI artifact CSP sanitization, path containment).

## Remote runtime

The optional `VITE_FLEET_PI_CHAT_RUNTIME_URL` environment variable (read in
`web/app/src/lib/pi/chat-runtime-url.ts`) points the browser at a remote
runtime. When set, paths under `/api/health`, `/api/chat`, `/api/projects`,
and `/api/workspace` are prefixed with that base URL; unset, the browser calls
the same-origin routes. This works because the handlers are process-agnostic
`Request → Response` functions.

## Where to read next

- [Web API](api--web-api) — the full endpoint reference: methods, paths,
  request bodies, response shapes, and status codes.
- [Daemon protocol](api--daemon-protocol) — the engine-side protocol Fleet
  depends on: socket identity checks, session create/attach, and the adapter
  contract v1.
- [Streaming chat](features--streaming-chat) — client-side transport
  behavior and reconnection.
- [ChatStreamEvent](primitives--chat-stream-event) — the wire frame type
  reference.

## Key source files

| File | Role |
| --- | --- |
| `web/app/src/routes/api/**` | TanStack Start route wrappers: 36 method/path combinations across chat.ts, chat/**, projects.ts, projects/**, workspace/**, health.ts (`/api/chat/session` GET additionally dispatches on `attachmentId`) |
| `web/server/src/handlers/**` | `Request → Response` handler functions, one per endpoint |
| `web/server/src/wrap-api-handler.ts` | `wrapApiHandler` error boundary + `safeErrorMessage` path redaction |
| `web/protocol/src/chat-protocol.ts` | Wire types: `ChatStreamEvent`, `ChatRequest`, response shapes |
| `web/app/src/lib/pi/chat-runtime-url.ts` | `VITE_FLEET_PI_CHAT_RUNTIME_URL` resolution |
