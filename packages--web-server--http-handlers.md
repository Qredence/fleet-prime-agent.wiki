# HTTP handlers: the API surface

## Active contributors

- Zachary BENSALEM

## Purpose

The 26 modules in `web/server/src/handlers/` are the entire REST + streaming surface between the browser and the bridge. Each module exports one or two `Request => Promise<Response>` functions, every body is validated with a zod schema from `@prime-agent/web-protocol/chat-protocol.zod` (or `fleet-contract`), and every function is wrapped in `wrapApiHandler` so failures become a JSON `FleetErrorEnvelope` instead of an HTML crash page.

The handlers do not declare paths. Paths are assigned by TanStack Start file routes in `web/app/src/routes/api/`, which import the functions from `@prime-agent/web-server` — the authoritative wire contract is documented in [web API](api--web-api); this page is the handler-level map.

## Key abstractions

- `wrapApiHandler` / `chatErrorEnvelope` / `safeErrorMessage` — uniform error handling; daemon transport failures become `NETWORK_DISCONNECTED`, local filesystem paths are scrubbed from messages, and an error's `status` property (400/404/...) is honored.
- `getBridge()` — every handler reaches [PrimeBridge](packages--web-server--prime-bridge) through the singleton.
- `getPrimeConfig()` — settings, model registry, auth storage, and the project registry.
- `cwdForRequest` — resolves `?projectId=` to a server-owned canonical cwd, defaulting to `getPrimeConfig().defaultCwd`.
- `ChatRequestSchema`, `ChatNewRequestSchema`, `ChatSettingsUpdateRequestSchema`, `SessionIdSchema`, `ProjectIdSchema`, ... — request validation from [web-protocol](packages--web-protocol).
- `chooseChatStartId` / `resolveChatStreamingBehavior` — helpers deciding whether a queued steer/follow-up continues the active assistant bubble or starts a fresh one.
- `sessionStatus` — shared classifier (`running` / `failed` / `idle` / `interrupted`) used by session listings.

## How it works

### Endpoint map

Methods and paths exactly as mounted in `web/app/src/routes/api/`:

**Health**

- `GET /api/health` — `handleHealthGet`: bridge kernel readiness for the request's cwd plus process uptime.

**Session and chat streaming**

- `POST /api/chat` — `handleChatPost`: the turn stream (NDJSON, not SSE — see below).
- `POST /api/chat/new` — `handleChatNewPost`: create a session in a project's cwd.
- `POST /api/chat/resume` — `handleChatResumePost`: resume by `sessionId` (optionally forcing a `projectId`, which forks the session into that project when it differs).
- `GET /api/chat/session` — `handleChatSessionGet`: eager-load messages, plan presentations, and presentation for a session.
- `GET /api/chat/sessions` — `handleChatSessionsGet`: normalized session list, optional `?projectId=` filter.
- `PATCH /api/chat/sessions` — `handleChatSessionRenamePatch`.
- `DELETE /api/chat/sessions` — `handleChatSessionDelete`.
- `POST /api/chat/abort` — `handleChatAbortPost`: abort the turn and cancel pending dialogs.

**SSE**

- `GET /api/chat/events` — `handleChatEventsGet`: the replay channel (below).

**Attachments and artifacts**

- `POST /api/chat/session` — `handleChatAttachmentsPost`: multipart upload, stored under `session-attachments/<sessionId>/` with the 25 MiB per-file / 100 MiB per-turn limits.
- `GET /api/chat/session?attachmentId=...` — `handleChatAttachmentGet`: serves the stored bytes inline (the route file dispatches on the presence of `attachmentId`).
- `PUT /api/chat/session` — `handleChatPlanPresentationPut`: upsert a plan presentation sidecar.
- `PUT /api/chat/artifacts` — `handleChatOpenUIArtifactPut`: validate and normalize an OpenUI HTML artifact, then `upsertPresentationArtifact`.

**Slash commands**

- `POST /api/chat/command` — `handleChatCommandPost`: TUI-parity commands implemented server-side (`session`, `name`, `context`, `system-prompt`, `export`, `reload`, `tree`, `fork`, `clone`); unknown commands 404.
- `GET /api/chat/commands` — `handleChatCommandsGet`: builtin list plus skill/prompt/extension commands from the resource loader.

**Models and providers**

- `POST /api/chat/model` — `handleChatModelPost`.
- `GET /api/chat/models` — `handleChatModelsGet`: registry models filtered by configured auth and enabled-model patterns, with thinking levels and defaults.
- `POST /api/chat/models/discover` — `handleChatModelsDiscoverPost`: OpenAI-compatible `/v1/models` discovery for custom OCC-family providers (10s timeout, discovered ids merged into `models.json`).
- `GET/POST/DELETE /api/chat/providers` — `handleChatProvidersGet/Post/Delete`: catalog + custom providers, credential storage in `AuthStorage`, custom registrations in `~/.prime/agent/models.json`.
- `POST /api/chat/providers/oauth` — `handleChatProvidersOAuthPost`: start/poll/continue/cancel OAuth login flows with a 16-minute TTL.

**Questions**

- `POST /api/chat/question` — `handleChatQuestionPost`: answer a pending dialog; 404 when it is no longer active.

**Settings and resources**

- `GET/PATCH /api/chat/settings` — `handleChatSettingsGet/Patch`: effective merged settings per cwd, patched through `SettingsManager` setters.
- `GET /api/chat/resources` — `handleChatResourcesGet`: packages, skills, prompts, extensions, themes, agents files, and diagnostics.

**Projects**

- `GET /api/projects` — `handleProjectsGet`: projects with live session counts and the full session list.
- `POST /api/projects` — `handleProjectsPost`: register by absolute path or directory token (201).
- `PATCH /api/projects?projectId=` — `handleProjectPatch`: rename.
- `DELETE /api/projects?projectId=` — `handleProjectDelete`: unregister (soft).
- `GET /api/projects/browse` — `handleProjectBrowseGet`: opaque 10-minute directory tokens for the folder picker.
- `POST /api/projects/fork` — `handleProjectSessionFork`: fork a session into another project (201).

**Workspace**

- `GET /api/workspace/tree` — `handleWorkspaceTreeGet`: bounded tree (depth 10, 100 entries per dir, ignored dirs like `node_modules`), returns only a display label for the root.
- `GET /api/workspace/file?path=` — `handleWorkspaceFileGet`: contained text file read, 1 MiB cap, binary detection.
- `GET /api/workspace/browse` — `handleWorkspaceBrowseGet`: permanently 410; directory browsing moved to `/api/projects/browse`.
- `POST /api/workspace/root` — 405 in the route file itself (the workspace root is fixed when Fleet starts; no server handler involved).

### NDJSON turn streaming, handler to client

`POST /api/chat` streams NDJSON rather than SSE because the response is one request-scoped turn:

1. `ChatRequestSchema.parse` validates the body; the session is resolved live or resumed by id (404 when unknown).
2. `validateManagedAttachments` verifies uploads (duplicates, byte-length mismatches, size caps → 400/413); images become `ImageContent` parts, text files are inlined into `<attachment>` blocks appended to the prompt, and workspace attachments add a context line.
3. Optional `model` / `thinkingLevel` is applied via `bridge.setModel` before prompting.
4. A `ReadableStream` writes a `start` frame (id from `chooseChatStartId`, `runId` of the in-flight run or `pending`, `FLEET_ADAPTER_CAPABILITIES`), then subscribes a bridge listener filtered by session id. Frames flow through until the terminal `done` (augmented with the current presentation) or `error` frame closes the stream.
5. `bridge.prompt(...)` is fired asynchronously; for backend session commands (`/compact`, `/refine`, `/goal`, `/autonomous`) the live frames are skipped and a synthetic `done` with `requestKind: "session-command"` is written from `sessionCommandResultText`. If the listener was lost (HMR, reconnect), a fallback `done` is synthesized from the canonical transcript so the browser never hangs in streaming state.

```mermaid
graph TD
    Client["Browser fetch POST /api/chat"] --> H["handleChatPost"]
    H --> V{"ChatRequestSchema + attachments valid?"}
    V -->|"no"| E400["400/413 JSON error"]
    V -->|"yes"| B["getBridge() session resolve"]
    B --> P["bridge.prompt fired async"]
    H --> S["ReadableStream NDJSON"]
    S -->|"start frame"| Client
    P --> BR["bridge listener fan-out"]
    BR -->|"delta / tool / state / presentation frames"| S
    BR -->|"done or error"| S
    S -->|"close"| Client
    Client2["Browser EventSource GET /api/chat/events"] --> EV["handleChatEventsGet"]
    EV --> RB["bridge.replaySince (RingBuffer)"]
    RB -->|"replay + live + 15s heartbeat"| Client2
```

### SSE replay channel

`handleChatEventsGet` requires `?sessionId=` and honors `Last-Event-ID` (header or `lastEventId` query). On connect it writes a `connected` frame carrying `FLEET_ADAPTER_CAPABILITIES` (the turn stream's `start` frame is never ring-buffered, so reconnecting clients would otherwise lose the capability gate). It then replays ring-buffer entries with `seq > cursor` through `shouldReplaySseEvent` — first-time clients (cursor 0) receive only still-pending `tool-Question` frames, since answered questions stay in the buffer without terminal frames — and a 15-second heartbeat comment keeps the stream alive. If the cursor fell behind the buffer (`overflowed`), the client gets an `agent_settled` "resync-required" state frame and should refetch `GET /api/chat/session`.

### Error envelopes

`wrapApiHandler` catches everything: daemon disconnect patterns (`/cannot send daemon command/i`, `/daemon is not connected/i`) become `{ code: "NETWORK_DISCONNECTED", remediation: { action: "reconnect" } }` with the raw transport detail logged server-side only; other errors become `{ code: "UNKNOWN_ERROR", message }` after `safeErrorMessage` replaces absolute paths (POSIX and Windows, quoted or bare) with `[local path]`. Handlers that need specific statuses either return `Response.json(..., { status })` directly or throw errors carrying a `status` property (e.g. `ManagedAttachmentValidationError`).

## Integration points

- [web-app](packages--web-app) — owns the route-to-path mapping in `web/app/src/routes/api/` and the client calls in [api-client](packages--web-app--api-client).
- [web API](api--web-api) — the wire contract: request/response shapes for every endpoint listed above.
- [prime-bridge](packages--web-server--prime-bridge) — all session operations; [daemon-runtime](packages--web-server--daemon-runtime) underneath.
- [chat protocol](packages--web-protocol) — request/response schemas, `FleetErrorEnvelope`, `FLEET_ADAPTER_CAPABILITIES`.
- [providers and models](features--providers-and-models) — the providers/models/settings handlers implement its UI needs.
- [workspace browsing](features--workspace-browsing) — tree/file handlers plus the project directory picker.
- [projects and sessions](features--projects-and-sessions) — project CRUD, session fork across projects.
- [managed kernels](features--managed-kernels) — the `/api/health` kernel gate.
- [streaming chat](features--streaming-chat) — the NDJSON + SSE behavior described here.

## Entry points for modification

- New endpoint: create `web/server/src/handlers/<area>.ts` exporting a `wrapApiHandler`-wrapped function, re-export from `web/server/src/index.ts`, then add the route file under `web/app/src/routes/api/` (the path only exists there).
- Changing a request shape: update the schema in `web/protocol` first; handlers only parse.
- Attachment limits: `MAX_ATTACHMENT_BYTES` / `MAX_TURN_ATTACHMENT_BYTES` come from `web/protocol/src/fleet-contract.ts`; storage rules live in `web/server/src/managed-attachments.ts`.
- OAuth flows: `startOAuthLogin` / `pollOAuthLogin` / `continueOAuthLogin` / `cancelOAuthLogin` in `web/server/src/handlers/chat-providers-oauth.ts` keep per-process state with a 16-minute TTL.
- Tests: per-handler suites under `web/server/src/__tests__/` use deterministic doubles; run from `web/server`.

## Key source files

| File | Purpose |
| --- | --- |
| `web/server/src/handlers/chat.ts` | `POST /api/chat` NDJSON turn stream. |
| `web/server/src/handlers/chat-events.ts` | `GET /api/chat/events` SSE replay channel. |
| `web/server/src/handlers/chat-new.ts` / `chat-resume.ts` / `chat-session.ts` / `chat-sessions.ts` | Session create, resume, eager-load, list/rename/delete. |
| `web/server/src/handlers/chat-attachments.ts` | Attachment upload and inline download. |
| `web/server/src/handlers/chat-command.ts` / `chat-commands.ts` | Server-side slash commands and the command catalog. |
| `web/server/src/handlers/chat-models.ts` / `chat-models-discover.ts` / `chat-model.ts` | Model listing, discovery, per-session selection. |
| `web/server/src/handlers/chat-providers.ts` / `chat-providers-oauth.ts` | Provider CRUD, credentials, OAuth login state machine. |
| `web/server/src/handlers/chat-question.ts` | Pending dialog answers. |
| `web/server/src/handlers/chat-settings.ts` / `chat-resources.ts` | Settings get/patch, resource listing. |
| `web/server/src/handlers/chat-openui-artifact.ts` / `chat-plan-presentation.ts` | Artifact and plan sidecar upserts. |
| `web/server/src/handlers/projects.ts` | Project CRUD, browse tokens, project fork, `sessionStatus`. |
| `web/server/src/handlers/workspace-tree.ts` / `workspace-file.ts` / `workspace-browse.ts` | Workspace reads (and the 410 stub). |
| `web/server/src/handlers/health.ts` | Kernel readiness + uptime probe. |
| `web/server/src/wrap-api-handler.ts` | The shared error envelope wrapper. |
| `web/app/src/routes/api/` | TanStack Start route files assigning methods and paths. |
