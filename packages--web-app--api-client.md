# The typed HTTP/SSE client

Active contributors: Zachary BENSALEM

The browser never talks to the engine directly. Every request goes through a small stack in `web/app/src/lib/pi/`: a base fetch layer with typed errors, a URL resolver for remote runtimes, a fully typed `chatClient` whose responses are validated against [web protocol](packages--web-protocol) zod schemas, and react-query hooks that cache catalog reads. This page covers that stack; how the resulting events become UI state is [client chat state](packages--web-app--chat-state).

## Purpose

- Give client components one typed entry point (`chatClient`) for all runtime endpoints.
- Validate every response body against `@prime-agent/web-protocol` zod schemas so malformed server output fails loudly instead of corrupting UI state.
- Consume the NDJSON turn stream and classify failures (forbidden session, unknown session, daemon disconnect) so callers can recover instead of dying.

## Key abstractions

- `fetchJson<T>` / `fetchValidatedJson<T>` / `parseWithSchema` (`web/app/src/lib/pi/chat-fetch.ts`) — base fetch with 401 retry, and zod-validated JSON.
- `ChatRequestError` (`web/app/src/lib/pi/chat-fetch.ts`) — thrown on any non-OK response; carries `status`, raw `body`, and the parsed `FleetErrorCode` / `FleetErrorRemediation` envelope.
- `readChatStream(response, onEvent)` (`web/app/src/lib/pi/chat-fetch.ts`) — NDJSON reader with a Zod fast/slow path and sequence tracking.
- `chatClient` (`web/app/src/lib/pi/chat-client.ts`) — the `ChatClient` object: ~30 typed methods covering sessions, projects, models, providers, settings, resources, workspace, attachments, plans, OpenUI artifacts, and questions.
- `resolveChatApiUrl` / `resolveChatRuntimeBaseUrl` (`web/app/src/lib/pi/chat-runtime-url.ts`) — optional `VITE_FLEET_PI_CHAT_RUNTIME_URL` base for all runtime paths.
- `chatQueryKeys` and the `useChat*` / `use*ChatProvider` hooks (`web/app/src/lib/pi/chat-queries.ts`) — TanStack Query layer.

## How it works

### URL resolution

`resolveChatApiUrl` prefixes a request path with the configured runtime base URL, but only for runtime prefixes: `/api/health`, `/api/chat`, `/api/projects`, `/api/workspace`. With no `VITE_FLEET_PI_CHAT_RUNTIME_URL` set (the normal local case) paths pass through unchanged, so the same code serves the TanStack dev server, the release build, and a remote runtime.

### Base fetch and typed errors

`fetchJson` attaches an `Authorization: Bearer` header from `getChatAuthBearerToken()` (a `null` stub in v1 — the tool binds to `127.0.0.1` with no auth), retries exactly once on 401 after clearing the cached token, and throws `ChatRequestError` for anything non-OK. The error's message prefers a JSON `message` field from the body; the body is also parsed for a `{ code, remediation }` envelope so UI code can react to typed `FleetErrorCode`s like `NETWORK_DISCONNECTED`. Classification helpers on the same file:

- `isForbiddenSessionError` — body contains "Session belongs to another user".
- `isUnknownSessionError` — `status === 404` from session loads.
- `isDaemonDisconnectError` — `code === "NETWORK_DISCONNECTED"` or the legacy messages "daemon is not connected" / "cannot send daemon command".
- `chatErrorFromStreamEvent` — rethrows an `error` frame as an `Error` that keeps its `code`.

### Response validation

`fetchValidatedJson` runs every parsed body through `parseWithSchema`, which `safeParse`s against a zod schema and throws `"<label> did not match the expected contract"` on mismatch. Request bodies are validated too: `chatClient` parses inputs with the request schemas (`ProjectCreateRequestSchema`, `ChatModelsDiscoverRequestSchema`, `ChatProviderUpdateRequestSchema`, …) before sending.

### The typed client

`web/app/src/lib/pi/chat-client.ts` declares the `ChatClient` type and the `chatClient` singleton. Endpoint map (all paths resolved through `resolveChatApiUrl`):

| Group | Methods | Wire |
| --- | --- | --- |
| Sessions | `createSession`, `loadSession`, `resumeSession`, `listSessions`, `renameSession`, `deleteSession`, `abortSession` | `POST /api/chat/new`, `GET /api/chat/session?…`, `POST /api/chat/resume`, `GET/PATCH/DELETE /api/chat/sessions`, `POST /api/chat/abort` |
| Turns | `streamMessage` | `POST /api/chat`, NDJSON response |
| Questions | `answerQuestion` | `POST /api/chat/question` |
| Attachments | `uploadAttachments` | multipart `POST /api/chat/session` (form: `sessionId` + `files`), response validated with `UploadedAttachmentSchema` |
| Plans | `upsertPlanPresentation` | `PUT /api/chat/session` |
| OpenUI artifacts | `upsertOpenUIArtifact` | `PUT /api/chat/artifacts` |
| Projects | `listProjects`, `createProject`, `renameProject`, `unregisterProject`, `browseProjectDirectories`, `forkSessionIntoProject` | `GET/POST/PATCH/DELETE /api/projects`, `GET /api/projects/browse`, `POST /api/projects/fork` |
| Models | `getModels`, `discoverModels` | `GET /api/chat/models`, `POST /api/chat/models/discover` |
| Providers | `getProviders`, `oauthLoginProvider`, `updateProvider`, `removeProvider` | `GET /api/chat/providers`, `POST /api/chat/providers/oauth`, `POST/DELETE /api/chat/providers` |
| Settings | `getSettings`, `updateSettings` | `GET/PATCH /api/chat/settings` |
| Resources & commands | `getResources`, `getCommands` | `GET /api/chat/resources`, `GET /api/chat/commands` |
| Workspace | `getWorkspaceTree`, `getWorkspaceFile`, `browseWorkspace` | `GET /api/workspace/tree`, `GET /api/workspace/file`, `GET /api/workspace/browse` |

Session-scoped queries build their query strings with `metadataUrl(metadata)` (`sessionId`, `projectId`, `openUI`).

### NDJSON streaming

`readChatStream` reads `response.body` with a `getReader()` loop and a `TextDecoder`, splitting buffered chunks on newlines. It has two paths per line:

1. **Fast path** — high-frequency frames (`delta`, `message`, `presentation`, `rlm`, legacy `thinking`) are plain `JSON.parse` and passed to `onEvent` unvalidated.
2. **Validated path** — structurally critical frames (`start`, `done`, `error`, `plan`, `state`, `tool`, `queue`, `reasoning`, `compaction`, `retry`, `payload`) are validated with `ChatStreamEventSchema` before delivery.

When a validated frame carries `sessionId` and `sequenceNumber`, `trackSequence` records the per-session, per-type cursor and warns on gaps — a cheap reordering/duplication detector for the replay channel.

```mermaid
sequenceDiagram
    participant C as Component (usePiChatMessaging)
    participant CC as chatClient
    participant F as chat-fetch
    participant S as web/server
    C->>CC: streamMessage(request, onEvent, signal)
    CC->>F: resolveChatApiUrl("/api/chat")
    CC->>S: POST /api/chat (ChatRequest)
    S-->>CC: 200 NDJSON stream
    loop each line
        CC->>F: readChatStream line
        F->>F: JSON.parse; zod for structural frames; sequence tracking
        F-->>C: onEvent(ChatStreamEvent)
    end
    alt non-OK response
        S-->>CC: 4xx/5xx body
        CC-->>C: throw ChatRequestError(status, code, remediation)
    end
```

`streamMessage` mirrors `fetchJson`'s auth behavior (bearer header, single 401 retry) and forwards an `AbortSignal` so `stop()` can cancel the in-flight turn.

## Error handling and session recovery

Recovery is cooperative across three layers:

- **Toast policy** — `notifyChatError` (`web/app/src/lib/pi/chat-error-notify.ts`) skips daemon-disconnect errors because the chat panel already renders them; everything else goes to the `Toaster`.
- **Forbidden/unknown session recovery** — `web/app/src/lib/pi/use-pi-chat-forbidden-session.ts` exports `tryRecoverForbiddenSession` and `tryRecoverUnknownSession`, which match the error classifiers above and run `runForbiddenSessionRecovery`: reset all conversation state, then `createSession(projectId)` and adopt the fresh session. Every stream consumer (`use-pi-chat.ts` init, `resumeSession`, `use-pi-chat-messaging.ts` send path) funnels failures through these.
- **Stream reconnection** — the turn stream is POST-scoped, so there is no client retry for it; out-of-turn pushes ride a separate SSE channel whose `Last-Event-ID` cursor and resync behavior belong to [client chat state](packages--web-app--chat-state).

One deliberate reconciliation rule: after a turn, `use-pi-chat-messaging.ts` re-fetches the canonical transcript (`loadSession`) and replaces streamed state — but never with an empty snapshot, so a transiently empty session load can't wipe a just-finished answer.

## TanStack Query integration

`web/app/src/lib/pi/chat-queries.ts` wraps `chatClient` reads in `useQuery` and writes in `useMutation`:

- Keys live in `chatQueryKeys`: `chat/models`, `chat/models/catalog`, `chat/providers`, `chat/resources`, `chat/commands`, `chat/settings`, `workspace/tree`, `projects` — each project-scoped where relevant.
- Settings, provider, and model mutations update their caches directly (`setQueryData`) and invalidate `chat/models`, `chat/settings`, `chat/resources`, `chat/commands` as appropriate, so the composer's model picker and the Settings dialog stay consistent.
- The conversation itself is **not** in react-query; it lives in `usePiChat` (see [client chat state](packages--web-app--chat-state)).

## Integration points

- [web protocol](packages--web-protocol): every request/response type and zod schema used here.
- [web server](packages--web-server): implements the handlers behind each endpoint; see [HTTP handlers](packages--web-server--http-handlers).
- [client chat state](packages--web-app--chat-state): the main consumer of `chatClient` and `readChatStream`.
- [chat stream event](primitives--chat-stream-event): the frame contract `readChatStream` validates.
- [data models](reference--data-models): persisted shapes these endpoints expose.

## Entry points for modification

- New endpoint: add the method to the `ChatClient` type and `chatClient` object in `web/app/src/lib/pi/chat-client.ts`, validate with the matching schema from `@prime-agent/web-protocol/chat-protocol.zod`, and add a react-query hook in `chat-queries.ts` if it is catalog data.
- New error semantics: extend the classification helpers in `web/app/src/lib/pi/chat-fetch.ts`; keep `ChatRequestError` the single non-OK transport error.
- Remote-runtime behavior: only `chat-runtime-url.ts` decides what gets prefixed; new runtime paths must be added to `RUNTIME_API_PREFIXES`.
- Streaming changes: `readChatStream` decides which frames pay the Zod cost — move a frame type between the fast and validated paths deliberately, and update the sequence-tracking key when adding per-session cursors.

## Key source files

| File | Purpose |
| --- | --- |
| `web/app/src/lib/pi/chat-fetch.ts` | Base fetch, `ChatRequestError`, NDJSON `readChatStream`, error classifiers, `metadataUrl`, `labelForState` |
| `web/app/src/lib/pi/chat-runtime-url.ts` | Runtime base URL resolution and path prefixes |
| `web/app/src/lib/pi/chat-client.ts` | The `ChatClient` type and `chatClient` singleton |
| `web/app/src/lib/pi/chat-queries.ts` | react-query keys, query and mutation hooks |
| `web/app/src/lib/pi/chat-error-notify.ts` | Toast policy for chat errors |
| `web/app/src/lib/pi/use-pi-chat-forbidden-session.ts` | Forbidden/unknown-session recovery |
| `web/app/src/lib/auth-stub.ts` | v1 bearer-token stubs consumed by the fetch layer |
