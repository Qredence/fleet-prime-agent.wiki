# Web API

**Active contributors:** Zachary BENSALEM

## Base URL and transport

Fleet is a local tool. The production launcher (`packages/fleet-prime/dist/web/launcher.mjs`, run by the `fleet-prime` bin) serves the client bundle and the API from one Node HTTP server bound to loopback — default `127.0.0.1:3000`, overridable with `--host`/`--port` (loopback hosts only: `127.0.0.1`, `localhost`, `::1`) — and prints `Fleet Prime interface: http://<host>:<port>` on startup. Requests whose `Host` or `Origin` header is not loopback are rejected with 403 "Loopback requests only". In development, `pnpm run dev:web` serves the same surface through Vite on port 3000; the client can additionally target a separate runtime base via `VITE_FLEET_PI_CHAT_RUNTIME_URL` (`web/app/src/lib/pi/chat-runtime-url.ts` applies it only to paths under `/api/health`, `/api/chat`, `/api/projects`, `/api/workspace`).

Two streaming transports share one frame vocabulary (see [chat stream event](primitives--chat-stream-event)):

- `POST /api/chat` returns an NDJSON turn stream (`application/x-ndjson; charset=utf-8`): one JSON object per line, ending at the turn's terminal frame.
- `GET /api/chat/events` is the SSE channel (`text/event-stream; charset=utf-8`) for everything outside the request/response of a single POST: live pushes, replay, dialogs raised by other clients.

## Authentication

None. `web/app/src/lib/auth-stub.ts` and `web/app/src/lib/pi/chat-fetch.ts` both state it: "v1 (Fleet Prime web): no auth — local tool bound to 127.0.0.1". The bearer-token plumbing exists but always returns `null`; `userId`/`userEmail` fields on `ChatRequest` are documented wire-only and stripped after validation. The security boundary is the loopback bind plus the launcher's Host/Origin check, not credentials — anyone who can reach the port is trusted with the local workspace, which is why the launcher refuses non-loopback binds outright.

## Endpoints

All routes are TanStack Start file routes in `web/app/src/routes/api/` that delegate to `handle*` functions exported from `web/server/src/index.ts` (implementations in `web/server/src/handlers/`).

### Health

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/health` | Liveness plus per-cwd IPython kernel readiness and process uptime (`web/server/src/handlers/health.ts`). |

### Session and chat

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/api/chat` | Send a turn; returns the NDJSON stream (`web/server/src/handlers/chat.ts`). |
| POST | `/api/chat/abort` | Abort the active run and cancel pending dialogs. |
| POST | `/api/chat/new` | Create a session in a project (registers the launch project if needed). |
| POST | `/api/chat/resume` | Resume a persisted session; returns messages, plan presentations, presentation. |
| GET | `/api/chat/session` | Load a session (`?sessionId=`, optional `?projectId=`, `?openUI=`). With `?attachmentId=` it returns the stored attachment bytes instead. |
| POST | `/api/chat/session` | Multipart attachment upload (`sessionId` + `files`). |
| PUT | `/api/chat/session` | Upsert a durable plan presentation (`ChatPlanPresentationUpsertRequest`). |
| GET | `/api/chat/sessions` | List sessions (optional `?projectId=` filter). |
| PATCH | `/api/chat/sessions` | Rename a session. |
| DELETE | `/api/chat/sessions` | Delete a session and its managed sidecars. |
| POST | `/api/chat/question` | Answer a pending dialog/question (`ChatQuestionAnswerRequest`). |
| POST | `/api/chat/command` | Server-side slash commands: `session`, `name`, `context`, `system-prompt`, `export`, `reload`, `tree`, `fork`, `clone` (`web/server/src/handlers/chat-command.ts`). |
| GET | `/api/chat/commands` | Slash command catalog (builtin + skills + prompts + extensions). |
| POST | `/api/chat/model` | Set the session model. |

### SSE events

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/chat/events` | Live + replayed frames for `?sessionId=` (`web/server/src/handlers/chat-events.ts`). |

### Models, resources, settings, providers

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/chat/models` | Model list (`?scope=all|enabled`, `?projectId=`); applies enabled-model patterns. |
| POST | `/api/chat/models/discover` | Discover models from a custom/OCC provider base URL. |
| GET | `/api/chat/resources` | Packages, skills, prompts, extensions, themes, agents files for a cwd. |
| GET | `/api/chat/settings` | Effective Pi settings (global merged with project). |
| PATCH | `/api/chat/settings` | Update Pi settings fields. |
| GET | `/api/chat/providers` | Provider rows (catalog + custom + OCC instances). |
| POST | `/api/chat/providers` | Store a credential or register a custom/OCC provider. |
| DELETE | `/api/chat/providers` | Remove a credential (and `models.json` registration for managed providers). |
| POST | `/api/chat/providers/oauth` | Start/poll/continue/cancel an OAuth login (device-code or callback flow). |
| PUT | `/api/chat/artifacts` | Validate and store an OpenUI HTML artifact as a presentation artifact. |

### Workspace

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/workspace/tree` | Workspace-relative file tree (root is a display label only). |
| GET | `/api/workspace/file` | Read one workspace file (`?path=`, `?projectId=`). |
| GET | `/api/workspace/browse` | Disabled: always 410, points at `/api/projects/browse`. |
| POST | `/api/workspace/root` | Disabled stub: always 405 ("The workspace root is fixed when Fleet starts"). |

### Projects

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/projects` | Projects plus all sessions with assignments (labels secret-redacted). |
| POST | `/api/projects` | Register a project (path or opaque directory token); 201. |
| PATCH | `/api/projects?projectId=` | Rename a project. |
| DELETE | `/api/projects?projectId=` | Unregister a project (sessions are kept). |
| GET | `/api/projects/browse` | Browse directories via expiring opaque tokens. |
| POST | `/api/projects/fork` | Fork a session's full history into another project; 201. |

## Error envelope

Every handler runs inside `wrapApiHandler` (`web/server/src/wrap-api-handler.ts`). Failures become a JSON `FleetErrorEnvelope`: `{ code, message, provider?, isTerminal?, remediation? }` where `code` is one of the twelve `FleetErrorCode` values (`AUTH_CREDENTIAL_EXPIRED`, `AUTH_MISSING`, `KERNEL_CRASH`, `KERNEL_TIMEOUT`, `CONTEXT_OVERFLOW`, `BUDGET_EXCEEDED`, `TOOL_TIMEOUT`, `RATE_LIMIT`, `NETWORK_DISCONNECTED`, `EXTENSION_ERROR`, `SESSION_ABORTED`, `UNKNOWN_ERROR`) and `remediation` carries one action (`open_settings_tab`, `restart_kernel`, `retry_turn`, `compact_context`, `expand_budget`, `reconnect`) plus a label. Daemon transport failures are shape-matched into `NETWORK_DISCONNECTED` with the canonical reconnect message; `safeErrorMessage` scrubs local filesystem paths before anything reaches the browser. HTTP status comes from the error's own `status` when between 400 and 599, else 500. On the client, `ChatRequestError` (`web/app/src/lib/pi/chat-fetch.ts`) parses the envelope back into `code` + `remediation`.

## Streaming semantics

NDJSON frames are single-line JSON objects; the client splits on `\n` and applies selective Zod validation (`readChatStream` in `web/app/src/lib/pi/chat-fetch.ts`). The SSE channel writes an initial `connected` frame (with `adapterCapabilities`), then replays the per-session ring buffer (`web/server/src/ring-buffer.ts`, capacity 500, per-session monotonic `seq` written as the SSE `id:`). Reconnects send `Last-Event-ID` (header, or `?lastEventId=`) and receive every frame with `seq` greater than it; if the requested cursor has fallen out of the buffer, the server emits a `state` frame with `name: "agent_settled"` and `message: "resync-required"` so the client refetches `/api/chat/session`. First-time connections additionally replay only still-pending `tool-Question` frames (`web/server/src/sse-replay.ts`). A `: heartbeat` comment every 15 s keeps intermediaries from closing the stream.

## One turn

```mermaid
sequenceDiagram
    participant B as Browser (use-pi-chat)
    participant R as POST /api/chat handler
    participant P as PrimeBridge
    participant D as Engine daemon
    B->>R: POST ChatRequest (sessionId, message, attachments)
    R->>P: resolve/resume session, validate attachments
    R-->>B: start frame (runId, adapterCapabilities)
    R->>P: prompt(..., queueIfBusy)
    P->>D: promptAndWait
    loop while the run executes
        D-->>P: agent events
        P-->>R: mapped ChatStreamEvent frames
        R-->>B: NDJSON delta / tool / state / presentation frames
        P-->>B: SSE pushes (same frames, via ring buffer)
    end
    D-->>P: turn settled
    P-->>R: promptAndWait resolves
    R-->>B: done frame (message + presentation)
    B->>B: revision-gated state update
```

## Where next

- [Web server handlers](packages--web-server--http-handlers) — the handler implementations behind every route.
- [API client](packages--web-app--api-client) — the typed client that consumes this surface.
- [Chat stream event](primitives--chat-stream-event) — frame vocabulary shared by NDJSON and SSE.
- [Daemon protocol](api--daemon-protocol) — what the handlers ultimately call.
