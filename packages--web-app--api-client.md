# API client layer

Active contributors: Zachary BENSALEM

The browser talks to the adapter through four modules in `web/app/src/lib/pi`: `chat-runtime-url.ts` (base URL resolution), `chat-fetch.ts` (fetch plumbing, errors, NDJSON reading), `chat-client.ts` (typed endpoint wrappers), and `chat-queries.ts` (React Query bindings). All types and zod schemas come from [Web protocol](packages--web-protocol); the endpoints themselves are the `/api` route wrappers described in [Web app](packages--web-app), backed by [Web server](packages--web-server) handlers.

## Purpose

Give the app a single typed, validated HTTP surface for the ~30 adapter endpoints, plus a streaming reader for NDJSON turn responses. Requests are schema-parsed before they leave the browser, and responses are schema-parsed before the app sees them, so protocol drift fails at the client boundary instead of inside reducers or components.

## Directory layout

| File | Role |
| --- | --- |
| `web/app/src/lib/pi/chat-runtime-url.ts` | Optional remote runtime base URL from `VITE_FLEET_PI_CHAT_RUNTIME_URL` |
| `web/app/src/lib/pi/chat-fetch.ts` | `fetchJson`, `fetchValidatedJson`, `readChatStream`, `ChatRequestError`, `labelForState` |
| `web/app/src/lib/pi/chat-client.ts` | `ChatClient` interface and the singleton `chatClient` object |
| `web/app/src/lib/pi/chat-queries.ts` | `chatQueryKeys` and `useQuery`/`useMutation` wrappers |
| `web/app/src/lib/query-client.ts` | React Query client factory (server-per-request, browser singleton) |
| `web/app/src/lib/auth-stub.ts` | `getChatAuthBearerToken` returns `null` in v1 |

## Key abstractions

| Abstraction | Definition | Notes |
| --- | --- | --- |
| `ChatClient` | interface in `chat-client.ts` | 31 methods covering sessions, projects, workspace, models, settings, providers, attachments, plan presentations, OpenUI artifacts, streaming |
| `chatClient` | exported object literal | default implementation; hooks accept `client?: ChatClient` so tests inject fakes |
| `ChatRequestError` | class in `chat-fetch.ts` | carries `status` and raw `body`; message extracts `message` from a JSON error body, else trims the raw body |
| `readChatStream` | function in `chat-fetch.ts` | consumes a `Response` body as NDJSON, one `ChatStreamEvent` per line |
| `resolveChatApiUrl` | function in `chat-runtime-url.ts` | prefixes known runtime paths with the remote base URL when configured |
| `chatQueryKeys` | const object | stable query-key tuples per resource, e.g. `["chat", "models", projectId ?? "default"]` |

## How it works

### Base URL resolution

`resolveChatRuntimeBaseUrl()` returns the trimmed `VITE_FLEET_PI_CHAT_RUNTIME_URL` env value or `""`. `isChatRuntimePath()` matches only the four runtime prefixes (`/api/health`, `/api/chat`, `/api/projects`, `/api/workspace`) as exact path or subpath, so `resolveChatApiUrl()` leaves non-runtime URLs untouched. When unset (the normal local case) every request is same-origin.

### Request plumbing

`fetchJson(url, init)` resolves the URL, builds headers via `withChatRequestHeaders` (adds a bearer token when one exists; v1 returns `null`, kept as an extension point), fetches, and on a 401 clears the cached token and retries exactly once. Non-2xx responses throw `ChatRequestError(status, body)`. `fetchValidatedJson` pipes the result through `parseWithSchema(schema, data, label)`, which throws `"… did not match the expected contract"` on zod failure.

`isForbiddenSessionError(error)` checks whether the error body contains `"Session belongs to another user"`; `use-pi-chat-forbidden-session.ts` uses it to trigger recovery (drop the stale session, create a fresh one) after daemon restarts invalidate stored session ids.

### NDJSON streaming

`readChatStream(response, onEvent)` decodes the `POST /api/chat` response incrementally:

1. Read chunks with `response.body.getReader()`, decode with `TextDecoder({ stream: true })`, split on `\n`, keep a partial-line buffer.
2. For each line, `JSON.parse` first, then branch on `type`. Structural frames (`start`, `done`, `error`, `plan`, `state`, `tool`, `queue`, `reasoning`, `compaction`, `retry`, `payload`) are validated with `ChatStreamEventSchema`. `delta` and unknown/legacy frames take the fast path without zod, because deltas dominate frame volume.
3. Sequence tracking: frames carrying `sessionId` + `sequenceNumber` update `expectedSequenceNumbers` keyed by `sessionId:eventType`; a gap larger than 1 logs a `console.warn` (detection only, no correction; the SSE replay channel handles recovery server-side).

`labelForState(state)` maps stream state names to deterministic composer labels ("Working", "Waiting", "Thinking", "Writing", "Executing"), mirroring the TUI's weighted-random working labels.

```mermaid
graph TD
    Hook["usePiChat / usePiChatMessaging"] -->|method call| Client["chatClient"]
    Client -->|request body zod parse| Protocol["@prime-agent/web-protocol schemas"]
    Client -->|resolveChatApiUrl| Fetch["fetchJson / readChatStream"]
    Fetch -->|fetch POST /api/chat| Wrapper["routes/api wrapper"]
    Fetch -->|response zod parse| Protocol
    Wrapper -->|Request -> Response| Handler["web/server handler"]
    Client -->|cached endpoints| Queries["chat-queries.ts"]
    Queries -->|React Query cache| Hook
```

### The chatClient surface

Representative methods, all thin but typed:

| Method | Endpoint | Validation |
| --- | --- | --- |
| `streamMessage(request, onEvent, signal)` | POST `/api/chat` | body streamed through `readChatStream` |
| `createSession(projectId, signal)` | POST `/api/chat/new` | `ChatSessionResponseSchema`; always sends `openUI: true` |
| `resumeSession(metadata)` | POST `/api/chat/resume` | `ChatSessionResponseSchema` |
| `loadSession(metadata)` | GET `/api/chat/session` | query built by `metadataUrl`, `ChatSessionResponseSchema` |
| `answerQuestion(request)` | POST `/api/chat/question` | `ChatQuestionAnswerResponseSchema` |
| `uploadAttachments(sessionId, files)` | POST `/api/chat/session` | multipart `FormData`; response parsed as `z.array(UploadedAttachmentSchema)` |
| `upsertPlanPresentation(request)` | PUT `/api/chat/session` | request parsed with `ChatPlanPresentationUpsertRequestSchema` first |
| `listProjects` / `createProject` / `renameProject` / `unregisterProject` | `/api/projects` GET/POST/PATCH/DELETE | project schemas |
| `getWorkspaceTree` / `getWorkspaceFile` / `browseWorkspace` | `/api/workspace/*` | workspace schemas |
| `getModels({ scope, projectId })` / `discoverModels` | GET/POST `/api/chat/models(+/discover)` | model schemas |
| `getProviders` / `oauthLoginProvider` / `updateProvider` / `removeProvider` | `/api/chat/providers(+/oauth)` | provider schemas |

Request bodies are parsed with the protocol's request schemas *before* serialization (e.g. `ProjectCreateRequestSchema.parse(request)`), so malformed outgoing payloads fail fast in the browser.

### React Query bindings

`lib/query-client.ts` builds clients with `staleTime: 60_000`, `retry: 1`, `refetchOnWindowFocus: false`; each server-side call creates a fresh client, while the browser keeps one module-level singleton. `chat-queries.ts` defines queries for models, model catalog (enabled only while the settings dialog is open, `scope: "all"`), providers, resources, commands, settings, workspace tree, and projects (`staleTime: 5_000`). Mutations invalidate dependent keys: settings updates invalidate models/resources/commands; provider updates, OAuth logins, and removals replace the providers cache and invalidate models and settings; model discovery invalidates models.

## Integration points

- Consumed by the [Chat state layer](packages--web-app--chat-state): `usePiChat` takes an optional `client` for test injection, and messaging hooks call `streamMessage`, `loadSession`, `createSession`, `upsertPlanPresentation`.
- Contract: [Web protocol](packages--web-protocol) zod schemas are the only source of truth for both request and response shapes.
- Server side: [Web server](packages--web-server) handlers; behavior of the two transports is covered in [Streaming chat](features--streaming-chat).
- File tree and preview consumers: [Workspace browsing](features--workspace-browsing).

## Entry points for modification

- Add an endpoint: protocol schema first, then a `chatClient` method, then a query hook if the data is cacheable, then the route wrapper in `src/routes/api/`.
- Change stream frame handling: `readChatStream` decides which frame types get zod validation; the reducer (not this layer) decides what frames do to state.
- Add auth later: implement `getChatAuthBearerToken`/`clearChatAuthBearerTokenCache` in `lib/auth-stub.ts`; the 401-retry-once plumbing already exists in both `fetchJson` and `streamMessage`.
