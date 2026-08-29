# Web API

Active contributors: Zachary BENSALEM

Full endpoint reference for the Fleet HTTP API. Routes live in
`web/app/src/routes/api/**` as TanStack Start server handlers; each delegates
to a `handle*` function in `web/server/src/handlers/**`. The in-repo source of
truth for this surface is `web/app/ARCHITECTURE.md`; protocol types are
defined in `web/protocol/src/chat-protocol.ts` and
`web/protocol/src/fleet-contract.ts`.

All non-streaming endpoints return JSON. Errors come back as
`{ message: string }` through `wrapApiHandler`
(`web/server/src/wrap-api-handler.ts`), with HTTP status taken from
`error.status` when present (400/404/413 etc.) and 500 otherwise. Local
filesystem paths are redacted from error messages by `safeErrorMessage`.
There is no authentication; the server binds to loopback only (see
[Security](security)).

## Chat turn lifecycle

| Method | Path | Purpose | Request | Response | Status codes |
| --- | --- | --- | --- | --- | --- |
| POST | `/api/chat` | Run one turn as an NDJSON stream | JSON `ChatRequest`: `sessionId`, `message`, optional `model`, `mode` (`agent`/`plan`/`harness`), `openUI`, `openUIArtifact`, `attachments` (≤16, ≤100 MiB uploads), `planAction` (`execute`/`refine`), `streamingBehavior` (`steer`/`followUp`) | `application/x-ndjson` stream of `ChatStreamEvent` frames | 400 missing `message`/`sessionId`; 404 unknown session; 413 attachment limit; stream closes on `done`/`error` frame |
| POST | `/api/chat/abort` | Abort the active run and cancel pending dialogs | `{ sessionId }` | `{ ok: true, sessionId }` | 400 missing sessionId |
| POST | `/api/chat/question` | Answer a pending dialog (confirm/select/input/questions) | `ChatQuestionAnswerRequest`: `sessionId`, `toolCallId`, `answer` (`ChatQuestionAnswer`: kind `single`/`multi`/`text`/`skip`/`questions`) | `{ ok: true }` | 400 missing ids; 404 dialog no longer active |

`POST /api/chat` resumes the session on the fly if it is not attached
(`bridge.getSession` falls back to `resumeSessionById`). Uploaded attachments
are validated against the managed store; images become image content parts,
text/JSON files are inlined as `<attachment>` context, workspace attachments
become `[Workspace attachment: <path>]` markers. Backend session commands
(`/compact`, `/refine`, `/goal`, `/autonomous`) are detected in the message
text: the turn stream then carries only a `start` frame plus one synthetic
`done` frame with `requestKind: "session-command"`, while live frames flow on
the SSE channel. The `start` frame carries `adapterCapabilities`
(`FLEET_ADAPTER_CAPABILITIES`); `done` frames carry the session
`presentation` (`PrimeAgentSessionPresentation`).

## Session management

| Method | Path | Purpose | Request | Response | Status codes |
| --- | --- | --- | --- | --- | --- |
| POST | `/api/chat/new` | Create a session in a project | `ChatNewRequest`: optional `projectId` (defaults to the project owning the server cwd), `thinkingLevel`, `mode`, `model`, `openUI` | `{ session: { sessionId, projectId }, messages: [], planPresentations: [], presentation }` | 200 |
| POST | `/api/chat/resume` | Reattach a persisted session | `{ sessionId }` + `ChatSessionMetadata` (`projectId`, `openUI`) | `{ session, messages, planPresentations, presentation }` (`ChatSessionResponse`) | 400 missing sessionId; 404 unknown session |
| GET | `/api/chat/session` | Fetch one session with hydrated transcript | `?sessionId=` required; `?projectId=` forces a project-scoped resume; `?openUI=true` | Same shape as resume | 400/404 |
| GET | `/api/chat/sessions` | Session picker rows | `?projectId=` filters by project | `{ sessions: ChatSessionInfo[] }` with `status` (`idle`/`running`/`interrupted`/`failed`), `messageCount`, `firstMessage` | 200 |
| PATCH | `/api/chat/sessions` | Rename a session | `{ sessionId, title }` (title 1-200 chars) | `{ ok: true, sessionId, title }` | 404 unknown session |
| DELETE | `/api/chat/sessions` | Delete a session (terminates the daemon worker first, then deletes the session file, attachments, and plan sidecars) | `{ sessionId }` in the request body | `{ ok: true, sessionId }` | 404 unknown session |

Note the GET overload on `/api/chat/session`: when the query string contains
`attachmentId`, the same route dispatches to the attachment download handler
(see [Attachments](#attachments--artifacts--plan) below).

## Models & settings

| Method | Path | Purpose | Request | Response | Status codes |
| --- | --- | --- | --- | --- | --- |
| POST | `/api/chat/model` | Set the model for a session | `{ sessionId, model: { provider, id } }` | `{ ok: true }` | 200 |
| GET | `/api/chat/models` | Model catalog | `?projectId=` selects settings scope; `?scope=all` disables the auth + enabled-pattern filter | `ChatModelsResponse`: `models` (`ChatModelInfo[]` with `key`, `reasoning`, `available`, `thinkingLevels`, `defaultThinkingLevel`), optional `selectedModelKey`/`defaultProvider`/`defaultModel`/`defaultThinkingLevel`, `diagnostics` | 200 |
| POST | `/api/chat/models/discover` | Probe an OpenAI-compatible provider's `/v1/models` | `{ providerId }` | `ChatModelsDiscoverResponse`: `{ providerId, models }`; discovered ids are persisted into `models.json`. Empty array on missing key/base URL/non-OCC api/fetch failure | 200 |
| GET | `/api/chat/settings` | Resolved Prime settings for a project | `?projectId=` | `ChatSettingsResponse`: `effective` (`ChatPiSettings`: compaction, retry, defaults, steering/follow-up modes, extensions, skills, prompts, themes, packages, transport), `project` overrides, `projectPath` label, `updateImpact`, `diagnostics` | 200 |
| PATCH | `/api/chat/settings` | Persist settings via `SettingsManager` | `ChatSettingsUpdateRequest`: `{ settings: ChatPiSettingsUpdate }` | Same `ChatSettingsResponse` after applying the patch | 200 |

## Providers

| Method | Path | Purpose | Request | Response | Status codes |
| --- | --- | --- | --- | --- | --- |
| GET | `/api/chat/providers` | Provider catalog: built-ins plus custom/OCC entries from `models.json`, with auth status | none | `{ providers: ChatProviderInfo[] }` (`id`, `name`, `envVarName`, `isConfigured`, optional `authType`/`supportsOAuth`/`providerFamily`/`api`/`baseUrl`/`modelIds`/`discoverable`) | 200 |
| POST | `/api/chat/providers` | Store credentials or register a custom provider | `ChatProviderUpdateRequest`: `providerId`, `apiKey`, optional `baseUrl`/`modelId`/`models`/`displayName`/`api`/`createOccInstance`. `providerId: "custom"` or `openai-chat-completions` + `createOccInstance` allocates a new id (`custom+<slug>` / OCC instance) | `ChatProviderUpdateResponse`: `{ success: true, providers }` | 400 missing displayName/baseUrl/model ids or unsupported api |
| DELETE | `/api/chat/providers` | Remove credentials; unregisters custom/OCC entries from `models.json` | `ChatProviderRemoveRequest`: `{ providerId }` | `ChatProviderRemoveResponse`: `{ success: true, providers }` | 200 |
| POST | `/api/chat/providers/oauth` | Start, poll, continue, or cancel an interactive OAuth login (device-code or pasted-redirect flows) | `ChatProviderOAuthLoginRequest`: `{ providerId }` to start; `{ loginId }` to poll; `{ loginId, promptAnswer }` to continue; `{ loginId, cancel: true }` to cancel | `ChatProviderOAuthLoginResponse`: `status` (`waiting`/`success`/`error`), `loginId`, optional `authUrl`/`userCode`/`instructions`/`prompt`/`error`/`providers`. Logins expire after 16 minutes | 400 cancel without loginId, unknown OAuth provider |

## Resources & commands

| Method | Path | Purpose | Request | Response | Status codes |
| --- | --- | --- | --- | --- | --- |
| GET | `/api/chat/resources` | Skills, prompts, themes, extensions, agents files, packages for a project | `?projectId=` | `ChatResourcesResponse` + `diagnostics` from resource loading | 200 |
| GET | `/api/chat/commands` | Slash-command autocomplete: builtins plus skill/prompt/extension commands | `?projectId=` | `ChatCommandsResponse`: `{ commands: ChatSlashCommandInfo[], diagnostics }` | 200 |
| POST | `/api/chat/command` | Execute a session slash command server-side | `{ sessionId, command, args? }`; commands: `session`, `name`, `context`, `system-prompt`, `export`, `reload`, `tree`, `fork`, `clone` | `{ ok: true, …command-specific fields }` (e.g. `usage`, `systemPrompt`, `tree`, fork result) | 400 missing args where required; 404 unknown command |

## Attachments, artifacts & plan

| Method | Path | Purpose | Request | Response | Status codes |
| --- | --- | --- | --- | --- | --- |
| POST | `/api/chat/session` | Upload turn attachments (multipart form) | `multipart/form-data`: `sessionId` + one or more `files` | `{ attachments: UploadedAttachment[] }` (attachmentId, name, mimeType, size). Failed sibling writes are rolled back | 400 no files; 404 unknown session; 413 >100 MiB per turn (25 MiB per file) |
| GET | `/api/chat/session?attachmentId=` | Download a managed attachment | `?sessionId=&attachmentId=` | Raw bytes with `Content-Type`, inline `Content-Disposition`, `nosniff` | 404 unknown session or attachment |
| PUT | `/api/chat/artifacts` | Upsert a validated OpenUI HTML artifact into the session presentation | `ChatOpenUIArtifactUpsertRequest`: `sessionId`, `assistantMessageId`, `artifactIndex`, `artifact` (`OpenUIHtmlArtifactPayload`, sanitized + ≤1 MB) | `ChatOpenUIArtifactUpsertResponse`: `{ artifact: PrimeAgentArtifact, presentation }` | 400 invalid payload or sanitization failure; 404 unknown session; 409 no assistant message to associate |
| PUT | `/api/chat/session` | Upsert a durable Plan-mode presentation sidecar | `ChatPlanPresentationUpsertRequest`: `sessionId`, `presentation` (`ChatPlanPresentation` with `assistantMessageId`, optional `clientMessageId`, typed `ChatPlanState`) | `{ presentation: ChatPlanPresentation }` | 404 unknown session; 409 association failure |

## Projects

| Method | Path | Purpose | Request | Response | Status codes |
| --- | --- | --- | --- | --- | --- |
| GET | `/api/projects` | All projects with session counts and session rows (titles redacted of secrets) | none | `ProjectListResponse`: `{ projects: ProjectSummary[], sessions }` | 200 |
| POST | `/api/projects` | Register a directory as a project | `ProjectCreateRequest`: `path` or `directoryToken`, optional `name` | `{ project: ProjectSummary }` | 201; 400 neither path nor token |
| PATCH | `/api/projects` | Rename a project | `?projectId=` + `{ name }` (1-256 chars) | `{ project: ProjectSummary }` | 200 |
| DELETE | `/api/projects` | Unregister a project (directory untouched) | `?projectId=` | `{ project }` | 200 |
| GET | `/api/projects/browse` | Browse directories with opaque tokens (10-minute TTL) | `?path=` for the first level, `?token=` to descend | `ProjectDirectoryBrowseResponse`: `pathLabel`, `directoryToken`, `parentToken`, `entries` | 200 |
| POST | `/api/projects/fork` | Fork a session into another project | `{ sessionId, targetProjectId }` | `{ sessionId, projectId }` | 201 |

`ProjectId` is opaque and server-owned (`web/server/src/project-registry.ts`,
persisted in `fleet-projects.json`); the browser must never derive paths from
it. Session-to-project mapping is resolved through the registry, not through
session metadata alone.

## Workspace

| Method | Path | Purpose | Request | Response | Status codes |
| --- | --- | --- | --- | --- | --- |
| GET | `/api/workspace/tree` | Bounded read-only file tree of the project root | `?projectId=` | `WorkspaceTreeResponse`: `{ root }` (display label only), `nodes` (`WorkspaceTreeNode[]`), `diagnostics`. Ignores dot-dirs and `node_modules`-style dirs; max depth 10, 100 entries per dir | 200 |
| GET | `/api/workspace/file` | Preview one file | `?projectId=` + `?path=` (workspace-relative) | `WorkspaceFileResponse`: `path`, `name`, `content`, `mediaType`, `size`, `status` (`ok`/`too-large` >1 MiB/`unsupported` for binary) | 400 empty path; 403 path escapes root; 404 not found |
| GET | `/api/workspace/browse` | Disabled | none | `{ message }` pointing at `/api/projects/browse` | 410 Gone |
| POST | `/api/workspace/root` | Rejected | none | `{ message: "The workspace root is fixed when Fleet starts" }` | 405 |

## Health

| Method | Path | Purpose | Request | Response | Status codes |
| --- | --- | --- | --- | --- | --- |
| GET | `/api/health` | Liveness + IPython kernel readiness for a project | `?projectId=` | `{ ok: true, kernel, uptimeMs }` | 200 |

## NDJSON turn stream (`POST /api/chat`)

Each line is one JSON `ChatStreamEvent` frame
(`web/protocol/src/chat-protocol.ts`, validated by `ChatStreamEventSchema`;
full reference in [ChatStreamEvent](primitives--chat-stream-event)).

| Frame | Role |
| --- | --- |
| `start` | First frame: message id (`id`), `runId`, `sessionId`, optional `requestKind` (`session-command`), `adapterCapabilities` |
| `delta` | Streamed assistant text chunk |
| `tool` | Tool part update (`ChatToolPart`, status transitions) |
| `rlm` | Recursive language model child activity (`PrimeAgentRlmChild`, optional `tree`) |
| `plan` | Plan-mode state (`mode`, `executing`, `completed`/`total`, `todos`) |
| `state` | Lifecycle signals (`agent_start`/`agent_end`/`agent_settled`/`turn_start`/`turn_end`/`message_start`/`message_end`) |
| `queue` | Steering / follow-up queue contents |
| `reasoning` | Controlled reasoning presentation (`reasoning-summary-v1`; raw thinking is never forwarded) |
| `presentation` | Session presentation snapshot (`PrimeAgentSessionPresentation`) |
| `message` | Full message replacement |
| `payload` | Single payload part update |
| `compaction` | Context compaction `start`/`end` with token stats |
| `retry` | Provider retry `start`/`end` with attempt metadata |
| `thinking` | Legacy frame from older adapters; current adapters never emit it and browsers ignore it |
| `done` | Terminal success: final `ChatMessage`, optional `presentation`, `sessionReset` flag |
| `error` | Terminal failure: `message`, optional `code`/`error` (`FleetErrorEnvelope` with typed `code` and `remediation`) |

Response headers: `Content-Type: application/x-ndjson; charset=utf-8`,
`Cache-Control: no-cache, no-store`, `X-Accel-Buffering: no`. The stream
closes on the first `error` frame or the first `done` frame without
`sessionReset` (a reattachment `done` with `sessionReset` is not terminal).

## SSE channel (`GET /api/chat/events`)

`handleChatEventsGet` (`web/server/src/handlers/chat-events.ts`) opens a
`text/event-stream` response for one session (`?sessionId=` required, 400
otherwise). Contract:

- **Connected frame.** The first event is always
  `{ type: "connected", sessionId, adapterCapabilities }`. Capabilities are
  re-advertised here because the NDJSON `start` frame is never ring-buffered,
  so a reconnecting client would otherwise lose them.
- **Replay via Last-Event-ID.** The `Last-Event-ID` header (or `?lastEventId=`
  fallback) is a per-session ring-buffer sequence number. The server replays
  all frames with `seq > lastEventId` from a 500-entry in-memory ring buffer
  (`web/server/src/ring-buffer.ts`), tagging each SSE event with `id: <seq>`.
  Sequence numbers are in-memory only and do not survive server restarts.
- **Overflow = resync-required.** If the cursor is behind the oldest retained
  entry, the server emits a
  `{ type: "state", state: { name: "agent_settled", message: "resync-required" } }`
  frame. Clients must rehydrate via `GET /api/chat/session` instead of
  trusting partial replay.
- **First-connect filtering.** With cursor 0, answered `tool-Question` frames
  still in the buffer are skipped; only dialogs currently pending in the
  `PendingDialogRegistry` are replayed (`shouldReplaySseEvent` in
  `web/server/src/sse-replay.ts`).
- **Heartbeat.** A `: heartbeat` comment every 15 seconds keeps the
  connection alive.

Browser reconnect behavior (EventSource per session, sessionStorage-persisted
cursor, NDJSON authoritative during an active turn) is documented in
[Streaming chat](features--streaming-chat).

## Key source files

| File | Role |
| --- | --- |
| `web/app/src/routes/api/chat.ts` | POST /api/chat route |
| `web/app/src/routes/api/chat/events.ts` | SSE route |
| `web/app/src/routes/api/chat/session.ts` | GET/POST/PUT overload: session fetch, attachment upload, plan presentation |
| `web/app/src/routes/api/chat/sessions.ts` | GET/PATCH/DELETE session list and mutations |
| `web/app/src/routes/api/chat/providers.ts`, `web/app/src/routes/api/chat/providers/oauth.ts` | Provider routes |
| `web/app/src/routes/api/projects.ts`, `web/app/src/routes/api/projects/browse.ts`, `web/app/src/routes/api/projects/fork.ts` | Project routes |
| `web/app/src/routes/api/workspace/tree.ts`, `web/app/src/routes/api/workspace/file.ts`, `web/app/src/routes/api/workspace/browse.ts`, `web/app/src/routes/api/workspace/root.ts` | Workspace routes |
| `web/app/src/routes/api/health.ts` | Health route |
| `web/server/src/handlers/*.ts` | One handler file per endpoint group |
| `web/server/src/wrap-api-handler.ts` | Error boundary + path redaction |
| `web/server/src/sse-replay.ts` | SSE replay filtering and legacy-entry normalization |
| `web/server/src/ring-buffer.ts` | 500-frame per-session replay buffer |
| `web/protocol/src/chat-protocol.ts` | All wire types referenced above |
| `web/protocol/src/fleet-contract.ts` | `SessionIdSchema`, `ProjectIdSchema`, attachment limits, `ChatToolPart` |
| `web/app/ARCHITECTURE.md` | In-repo source of truth for the wire surface |
