# Fleet Web HTTP API

Active contributors: Zachary BENSALEM

The Fleet Web HTTP API is the wire surface between the browser UI
(`web/app`) and the engine adapter (`web/server`). Every endpoint is a thin
TanStack Start route under `web/app/src/routes/api/` delegating to a
process-agnostic `Request -> Response` handler in
`web/server/src/handlers/`, which drives the in-process `PrimeBridge`
singleton (`web/server/src/prime-bridge.ts`). There is no authentication
layer; the dev server binds to `127.0.0.1`.

Handler internals (bridge, ring buffers, dialogs, sidecar stores) are covered
in [packages/web-server.md](packages--web-server); end-to-end streaming
behavior is in [features/streaming-chat.md](features--streaming-chat);
how this differs from the daemon surface is in
[index.md](api) and [overview/architecture.md](overview--architecture).

## Framing conventions

### Error envelope (`web/server/src/wrap-api-handler.ts`)

Every handler runs inside `wrapApiHandler`, which catches thrown errors and
returns:

```json
{ "message": "<error message>" }
```

with status taken from `error.status` when it is a number in `[400, 600]`,
otherwise `500`. Consequences worth knowing:

- Explicit `Response.json({ message }, { status })` branches in handlers
  produce clean 400/404/409/413 responses.
- Zod `.parse()` failures (`web/protocol/src/schemas/*.ts`) have no `status`,
  so they surface as `500` with the Zod issue text. Several handlers soften
  this with `request.json().catch(() => ({}))`, which turns a malformed body
  into an empty object before parsing.
- `badRequest()` helpers in
  `web/server/src/handlers/chat-providers.ts` attach `status: 400` to plain
  errors so they map through the wrapper correctly.

### NDJSON turn stream (`POST /api/chat`)

Response headers: `Content-Type: application/x-ndjson; charset=utf-8`,
`Cache-Control: no-cache, no-store`, `Connection: keep-alive`,
`X-Accel-Buffering: no`. Each frame is one JSON object per line
(`JSON.stringify(frame)` followed by `\n`). Frame types are the
`ChatStreamEvent` union in `web/protocol/src/chat-protocol.ts`:

| Order | Type | Notes |
| ----- | ---- | ----- |
| first | `start` | Carries `id` (assistant message id), `runId`, `sessionId`, optional `requestKind: "session-command"`, and `adapterCapabilities` (`FLEET_ADAPTER_CAPABILITIES`: `protocolVersion: 1`, `schemaRevision: 1`, features `["reasoning-summary-v1"]`). |
| middle | `delta`, `tool`, `plan`, `state`, `queue`, `presentation`, `message`, `reasoning`, `compaction`, `retry` | Mixed content/lifecycle frames. Legacy `thinking` frames may still appear; browsers ignore them. |
| last | `done` or `error` | Stream closes after either. `done` carries the final `ChatMessage`. |

Details encoded in `web/server/src/handlers/chat.ts`:

- `streamingBehavior` defaults to `"steer"`; `"followUp"` queues instead.
  Only a queued steer/follow-up may continue the active assistant bubble;
  a normal send always gets a fresh message id (`chooseChatStartId`).
- Requests parsed as backend session commands (`name`, `context`,
  `system-prompt`, `export`, `tree`, `fork`, `clone` — see
  `web/server/src/session-commands.ts`) do not forward live turn frames;
  their POST response ends with a synthetic `done` carrying
  `requestKind: "session-command"` and the command result as message text.
- Workspace attachments become `[Workspace attachment: <path>]` context
  lines; image uploads are inlined as base64 image content; text uploads are
  wrapped in `<attachment>` blocks.

### SSE event channel (`GET /api/chat/events`)

Response headers mirror the NDJSON ones with
`Content-Type: text/event-stream; charset=utf-8`. Wire format per event:

```
id: <seq>
event: message
data: <one JSON ChatStreamEvent>

```

Semantics implemented in `web/server/src/handlers/chat-events.ts` and
`web/server/src/ring-buffer.ts`:

- On connect the server writes an unsequenced `connected` frame containing
  `sessionId` and `adapterCapabilities` (the NDJSON `start` frame is never
  ring-buffered, so reconnecting clients would otherwise lose it).
- Live frames are appended to a per-session `RingBuffer` (capacity 500,
  monotonic `seq` starting at 1) and flushed to listeners.
- Reconnect cursor: the `Last-Event-ID` header, falling back to a
  `?lastEventId=` query parameter. The server replays buffered entries with
  `seq > cursor`.
- Cursor `0` (fresh client): still-pending `tool-Question` frames are
  replayed, already-answered ones are filtered out
  (`web/server/src/sse-replay.ts`).
- Overflow (cursor behind the oldest retained entry): the server emits an
  unsequenced `{type: "state", state: {name: "agent_settled", message:
  "resync-required"}}` frame; clients fall back to `GET /api/chat/session`
  for a full refetch.
- A `: heartbeat` comment is sent every 15 seconds. Client disconnect aborts
  the stream via `request.signal`.

## Endpoint reference

Verified against `web/app/src/routes/api/**/*.ts` and their
`web/server/src/handlers/*` targets.

### Turn streaming

| Method | Path | Purpose | Request | Response / errors |
| ------ | ---- | ------- | ------- | ----------------- |
| POST | `/api/chat` | Run one agent turn; returns the NDJSON stream above. | JSON `ChatRequest`: `sessionId` (required, else 400), `message` string (required, else 400), `model?` `{provider, id, thinkingLevel?}`, `mode?` (`agent\|plan\|harness`), `openUI?`, `attachments?` (max 16, uploads capped at 100 MiB per turn), `planAction?` (`execute\|refine`), `streamingBehavior?` (`steer\|followUp`). Unknown sessions resolve via `resumeSessionById` or 404. Attachment problems: 400 unknown attachment, 400/413 validation. | NDJSON `ChatStreamEvent[]` |
| GET | `/api/chat/events` | SSE push channel + ring-buffer replay. | Query `sessionId` (required, else 400), optional `lastEventId`; `Last-Event-ID` header preferred. | SSE frames per framing section |
| POST | `/api/chat/abort` | Abort the running turn and cancel pending dialogs. | JSON `{sessionId}` (required, else 400). | `{ok: true, sessionId}` |
| POST | `/api/chat/question` | Answer a pending tool-Question dialog. | JSON `ChatQuestionAnswerRequest`: `sessionId`, `toolCallId`, `answer` `{kind: single\|multi\|text\|skip, questionId?, selectedIds?, text?}`. Missing ids: 400. Inactive/expired question (60 s registry timeout): 404 `{ok: false, message}`. | `{ok: true}` |

### Session lifecycle

| Method | Path | Purpose | Request | Response / errors |
| ------ | ---- | ------- | ------- | ----------------- |
| POST | `/api/chat/new` | Create a project-scoped session. | JSON `ChatNewRequest`: `projectId?`, `thinkingLevel?`, `mode?`, `model?`. Without `projectId` the default cwd's project is reused or registered. IPython kernel readiness is warmed in the background. | `{session: {sessionId, projectId}, messages: [], planPresentations: [], presentation}` |
| POST | `/api/chat/resume` | Hydrate an existing session. | JSON `{sessionId}`. Missing: 400; unknown: 404. | `ChatSessionResponse`: `{session, messages, planPresentations, presentation}` |
| GET | `/api/chat/session` | One session + messages. | Query `sessionId` (required, else 400). Unknown: 404. With `attachmentId` instead, see attachments row. | `ChatSessionResponse` (same shape as resume) |
| GET | `/api/chat/sessions` | Session picker rows. | Optional `?projectId=` filter. Rows carry `title` (name, first message, or id prefix), ISO timestamps, `status` (`idle\|running\|interrupted\|failed`), `messageCount`, `firstMessage`. | `{sessions: ChatSessionInfo[]}` |
| PATCH | `/api/chat/sessions` | Rename a session. | JSON `{sessionId, title}` (title trimmed, 1..200 chars). Unknown: 404. | `{ok: true, sessionId, title}` |
| DELETE | `/api/chat/sessions` | Delete a session. | JSON `{sessionId}`. Unknown: 404. | `{ok: true, sessionId}` |
| POST | `/api/chat/model` | Set session model. | JSON `{sessionId, model: {provider, id}}`. | `{ok: true}` |
| PUT | `/api/chat/session` | Upsert a durable Plan-mode presentation. | JSON `ChatPlanPresentationUpsertRequest`. Associates the record with a hydrated assistant message id; unassociatable: 409. | `{presentation: ChatPlanPresentation}` |
| POST | `/api/chat/session` | Upload managed attachments. | Multipart form: `sessionId` + `files` (total <= 100 MiB, else 413). Failed batches roll back sibling writes. | `{attachments: UploadedAttachment[]}` |
| GET | `/api/chat/session?attachmentId=` | Download one managed attachment. | Query `sessionId` + `attachmentId` (UUID). Unknown session/attachment: 404. | Raw bytes with `Content-Type`, inline `Content-Disposition`, `Cache-Control: private, no-store` |
| POST | `/api/chat/command` | Backend slash-command execution. | JSON `{sessionId, command, args?}`. Supported: `session`, `name`, `context`, `system-prompt`, `export`, `reload`, `tree`, `fork` (requires entry id), `clone`. Unknown command: 404; missing args for `name`/`fork`: 400. | `{ok: true, ...command-specific}` |

### Models, providers, settings

| Method | Path | Purpose | Request | Response / errors |
| ------ | ---- | ------- | ------- | ----------------- |
| GET | `/api/chat/models` | Model catalog. | Query `scope=all\|enabled` (default `enabled` filters to providers with configured auth plus `enabledModels` patterns). Includes thinking levels, context window, availability, defaults, `selectedModelKey`. | `ChatModelsResponse` |
| POST | `/api/chat/models/discover` | Probe an OpenAI-compatible `/v1/models` endpoint (OCC-family custom providers only). | JSON `{providerId}`. Any failure (missing key, non-OCC api, fetch error, timeout 10 s) yields `{providerId, models: []}` rather than an error. Discovered ids persist into `models.json`. | `{providerId, models: ChatModelInfo[]}` |
| GET | `/api/chat/providers` | Provider catalog + credential status (builtin, custom `custom+<slug>`, OCC instances). | none | `{providers: ChatProviderInfo[]}` |
| POST | `/api/chat/providers` | Store credentials; register/update custom providers in `models.json`. | JSON `ChatProviderUpdateRequest`: `providerId`, `apiKey`, `baseUrl?`, `modelId?`, `displayName?`, `createOccInstance?`, `api?`, `models?`. `displayName` required when creating instances; http(s) `baseUrl` enforced (400 otherwise). | `{success: true, providers}` |
| DELETE | `/api/chat/providers` | Remove credentials; drop `models.json` entries for managed providers. | JSON `{providerId}`. | `{success: true, providers}` |
| POST | `/api/chat/providers/oauth` | Start/poll/continue/cancel interactive OAuth login. | JSON `{providerId, loginId?, promptAnswer?, cancel?}`. Cancel without `loginId`: 400; unknown OAuth provider: 400. Device-code flows return `authUrl` + `userCode`; callback flows accept `promptAnswer`. | `ChatProviderOAuthLoginResponse`: `{status: waiting\|success\|error, loginId?, authUrl?, userCode?, instructions?, prompt?, error?, providers?}` |
| GET | `/api/chat/settings` | Resolved effective settings for a project. | Optional `?projectId=` (default cwd otherwise). | `{diagnostics, effective: ChatPiSettings, project, projectPath, updateImpact}` |
| PATCH | `/api/chat/settings` | Persist settings via the engine `SettingsManager`. | JSON `{settings: Partial<ChatPiSettingsUpdate>}`. Returns the rebuilt response. | Same shape as GET |

### Resources and commands

| Method | Path | Purpose | Request | Response / errors |
| ------ | ---- | ------- | ------- | ----------------- |
| GET | `/api/chat/resources` | Skills, prompts, themes, extensions, AGENTS files, package sources for a project. | Optional `?projectId=`. | `{packages, skills, prompts, extensions, themes, agentsFiles, diagnostics}` |
| GET | `/api/chat/commands` | Slash-command autocomplete: builtin table plus skill (`skill:<name>`), prompt, and extension commands. | Optional `?projectId=`. Skill commands honor the `enableSkillCommands` setting. | `{commands: ChatSlashCommandInfo[], diagnostics}` |

### Projects

| Method | Path | Purpose | Request | Response / errors |
| ------ | ---- | ------- | ------- | ----------------- |
| GET | `/api/projects` | Registry listing plus all sessions with project assignments (titles/first messages secret-redacted). | none | `{projects: ProjectSummary[], sessions: [...]}` |
| POST | `/api/projects` | Register a project. | JSON `{path? \| directoryToken?, name?}` (one of path/token required). | 201 `{project: ProjectSummary}` |
| PATCH | `/api/projects` | Rename a project. | Query `?projectId=`, JSON `{name}` (1..256 chars). | `{project}` |
| DELETE | `/api/projects` | Unregister a project. | Query `?projectId=`. | `{project}` |
| GET | `/api/projects/browse` | Opaque-token directory picker for registration. | Query `path?` or `token?`. | `{pathLabel, directoryToken, parentToken, entries: [{directoryToken, name, pathLabel, hasChildren}]}` |
| POST | `/api/projects/fork` | Fork a session into another project. | JSON `{sessionId, targetProjectId}`. | 201 `{sessionId, projectId}` |

### Workspace browsing

Workspace roots are server-owned; the browser only ever sees labels and
workspace-relative paths (`web/server/src/project-request.ts`,
`web/server/src/workspace-paths.ts`).

| Method | Path | Purpose | Request | Response / errors |
| ------ | ---- | ------- | ------- | ----------------- |
| GET | `/api/workspace/tree` | Shallow workspace tree (depth 3, 100 entries per directory, dotfiles and build dirs skipped). | Optional `?projectId=` selects the root. Read failures collect into `diagnostics`. | `{root: <safe label>, nodes: WorkspaceTreeNode[], diagnostics}` |
| GET | `/api/workspace/file` | File preview. | Query `path` (required, else 400), optional `?projectId=`. Outside root: 403; missing/not a file: 404/400. Over 1 MiB: `status: "too-large"` with empty content; binary sample: `status: "unsupported"`. | `WorkspaceFileResponse` |
| GET | `/api/workspace/browse` | Disabled legacy root switcher. | any | 410 `{message}` directing callers to `/api/projects/browse` |
| POST | `/api/workspace/root` | Disabled root rebinding. | none | 405 `{message: "The workspace root is fixed when Fleet starts"}` |

### Health

| Method | Path | Purpose | Request | Response |
| ------ | ---- | ------- | ------- | -------- |
| GET | `/api/health` | Liveness plus per-cwd IPython kernel readiness. | Optional `?projectId=`. | `{ok: true, kernel: {ok, reason?}, uptimeMs}` |

## Capability negotiation

Both the NDJSON `start` frame and the SSE `connected` frame advertise
`FLEET_ADAPTER_CAPABILITIES` from `web/protocol/src/chat-protocol.ts`
(`protocolVersion: 1`, `schemaRevision: 1`, feature
`reasoning-summary-v1`). Browsers gate optional behavior on features they
recognize and tolerate unknown ones; this is separate from (and unrelated
to) the daemon's `DAEMON_PROTOCOL_VERSION` machinery described in
[daemon-protocol.md](api--daemon-protocol).
