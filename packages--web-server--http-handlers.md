# HTTP handlers

Active contributors: Zachary BENSALEM

`web/server/src/handlers/` contains 26 modules exporting
`Request → Response` handler functions. They are process-agnostic: no
framework, no globals beyond the shared singletons, and no direct
`prime-agent` imports except for types and `SessionSummary` rows. `web/app`
mounts each export under an `/api` route; the full endpoint table lives in
the [web API reference](api--web-api). This page covers handler
internals: what each one does and which support module it leans on.

## Purpose

- Parse and validate request bodies with zod schemas from
  [web-protocol](packages--web-protocol) (shared with the browser).
- Delegate session work to the [PrimeBridge](packages--web-server--prime-bridge) singleton
  (`getBridge()`) and configuration work to `getPrimeConfig()` from
  [prime-config](packages--web-server).
- Produce JSON or streaming responses; surface failures as safe JSON errors.

Every handler is wrapped in `wrapApiHandler`
(`web/server/src/wrap-api-handler.ts`): thrown errors become
`Response.json({ message })` with the error's numeric `status` preserved when
it is 4xx/5xx (otherwise 500), and `safeErrorMessage` redacts absolute
filesystem paths before any message reaches the browser.

## Handler inventory

### Turn and replay

| Handler export | File path | Behavior |
| --- | --- | --- |
| `handleChatPost` | `web/server/src/handlers/chat.ts` | `POST /api/chat`: validates `ChatRequestSchema`, resolves/validates upload attachments, builds the prompt with attachment context, then streams one turn as NDJSON frames |
| `handleChatEventsGet` | `web/server/src/handlers/chat-events.ts` | `GET /api/chat/events?sessionId=`: SSE channel with ring-buffer replay and 15s heartbeats |
| `handleChatAbortPost` | `web/server/src/handlers/chat-abort.ts` | Aborts a session; the bridge also cancels all pending dialogs |
| `handleChatQuestionPost` | `web/server/src/handlers/chat-question.ts` | Answers a pending dialog by `toolCallId`; 404 when no longer active |
| `handleChatNewPost` | `web/server/src/handlers/chat-new.ts` | Creates a session in a project (registering the default cwd as a project when needed), applies model/thinking, returns empty transcript + presentation |
| `handleChatResumePost` | `web/server/src/handlers/chat-resume.ts` | Resumes by sessionId with optional projectId/openUI; returns messages, plan presentations, presentation |
| `handleChatSessionGet` | `web/server/src/handlers/chat-session.ts` | One session + hydrated messages + plan presentations + presentation |
| `handleChatSessionsGet` | `web/server/src/handlers/chat-sessions.ts` | Session picker list with project assignment and status |
| `handleChatSessionRenamePatch` / `handleChatSessionDelete` | `web/server/src/handlers/chat-session-mutations.ts` | Rename (1-200 chars) and delete |
| `handleChatCommandPost` | `web/server/src/handlers/chat-command.ts` | TUI-parity slash commands: session, name, context, system-prompt, export, reload, tree, fork, clone |
| `handleChatCommandsGet` | `web/server/src/handlers/chat-commands.ts` | Command autocomplete: builtin list + skills/prompts/extensions from the cwd resource loader, with diagnostics |

`handleChatPost` internals worth knowing:

- `chooseChatStartId` gives a queued steer/follow-up the active assistant
  bubble id (`mapperState.currentMessageId` when `inRun` and the session is
  streaming) and every normal send a fresh UUID, so deltas cannot replace an
  older turn after an interrupted run.
- The response is a `ReadableStream` of NDJSON. It subscribes with
  `bridge.addEventListener`, writes a `start` frame carrying
  `FLEET_ADAPTER_CAPABILITIES`, fires `bridge.prompt`, and closes on the
  first terminal `done` (non-reset) or `error` frame. `done` frames get the
  current presentation attached.
- Backend session commands (`/compact`, `/refine`, `/goal`, `/autonomous`,
  parsed by `web/server/src/session-commands.ts`) skip live relay: the POST
  writes its own synthetic `done` frame whose text is derived from the
  resulting presentation.
- If the prompt settles without a terminal frame being seen (listener lost to
  HMR or reconnect), the handler recovers from the canonical transcript via
  `bridge.getMessages` instead of leaving the browser streaming forever.
- Attachments: upload attachments are validated by
  `web/server/src/managed-attachments.ts` (400/413 mapped through), images
  become `ImageContent`, text/JSON files are inlined as `<attachment>`
  blocks, other files become context markers; workspace attachments add a
  `[Workspace attachment: ...]` marker.

`handleChatEventsGet` internals:

- Emits a `connected` frame with capabilities first, because the POST
  `start` frame is never ring-buffered.
- Replays from `Last-Event-ID` (header or `?lastEventId=`); when cursor 0 is
  used (first-time client), only `tool-Question` frames whose dialog is still
  pending are replayed (`shouldReplaySseEvent` in
  `web/server/src/sse-replay.ts`); `normalizeSseReplayEvent` unwraps
  pre-fix wrapped entries left across an HMR boundary.
- Live updates flush the ring buffer forward under a listener; overflow with
  a positive cursor emits `state: resync-required` so the client refetches
  `/api/chat/session`.

### Models, providers, settings

| Handler export | File path | Behavior |
| --- | --- | --- |
| `handleChatModelPost` | `web/server/src/handlers/chat-model.ts` | Sets the session model through the bridge (validates against `ModelRegistry`) |
| `handleChatModelsGet` | `web/server/src/handlers/chat-models.ts` | Lists models (`scope=all|enabled`), auth availability, thinking levels, defaults from settings |
| `handleChatModelsDiscoverPost` | `web/server/src/handlers/chat-models-discover.ts` | OCC-family `/v1/models` probe; discovered ids are persisted via `addCustomProviderModelIds` |
| `handleChatProvidersGet` | `web/server/src/handlers/chat-providers.ts` | Provider catalog: builtins + custom + default OCC slot, with auth status and env-var hints |
| `handleChatProvidersPost` | `web/server/src/handlers/chat-providers.ts` | Stores credentials for builtins; registers/updates custom + OCC instances in `models.json` and `auth.json` |
| `handleChatProvidersDelete` | `web/server/src/handlers/chat-providers.ts` | Removes auth; also deletes the `models.json` entry for custom/OCC providers |
| `handleChatProvidersOAuthPost` | `web/server/src/handlers/chat-providers-oauth.ts` | Start/poll/continue/cancel OAuth login flows |
| `handleChatSettingsGet` / `handleChatSettingsPatch` | `web/server/src/handlers/chat-settings.ts` | Effective/project settings view and per-field `SettingsManager` writes |

Support modules:

- `web/server/src/custom-provider-store.ts` reads and rewrites
  `~/.prime/agent/models.json` (tolerating `//` comments and trailing
  commas). Upserts preserve fields the UI does not manage (compat,
  modelOverrides, headers) and other providers; writes are
  temp-file-then-rename. Secrets live in `auth.json` under an env-var
  reference (`envVarNameForManagedProvider`), never inline in models.json.
- `web/server/src/prime-provider-env-map.ts` mirrors the engine's private
  provider→env-var map for the Settings UI labels; adding an upstream builtin
  provider requires adding an entry here or the hint renders empty.
- `chat-providers-oauth.ts` keeps login sessions in a module-level map with
  16-minute TTLs, bridging the engine's callback-based
  `authStorage.login(providerId, callbacks)` into pollable snapshots;
  `onPrompt`/`onManualCodeInput` pause until the client posts a
  `promptAnswer`.

### Presentations and attachments

| Handler export | File path | Behavior |
| --- | --- | --- |
| `handleChatOpenUIArtifactPut` | `web/server/src/handlers/chat-openui-artifact.ts` | Validates and stores an OpenUI HTML artifact as a durable presentation artifact |
| `handleChatPlanPresentationPut` | `web/server/src/handlers/chat-plan-presentation.ts` | Upserts a plan presentation sidecar keyed to an assistant message |
| `handleChatAttachmentsPost` | `web/server/src/handlers/chat-attachments.ts` | multipart upload into managed storage (8-at-a-time writes, rollback of siblings on failure) |
| `handleChatAttachmentGet` | `web/server/src/handlers/chat-attachments.ts` | Streams one attachment back with nosniff + inline disposition |
| `handleChatResourcesGet` | `web/server/src/handlers/chat-resources.ts` | Skills, prompts, extensions, themes, agents files, packages for a cwd |

- OpenUI artifacts are sanitized in web-protocol
  (`validateAndNormalizeOpenUIHtmlArtifact`, strict CSP, 1MB cap) before the
  handler associates them with an assistant message. Association falls back
  from exact id match to a stored-artifact match on `artifactIndex` +
  clientMessageId to the last hydrated assistant message; a deterministic
  artifact id (`stablePresentationId`) makes retries idempotent.
- Plan presentations live in
  `session-plan-presentations/<sessionId>/presentations.json`
  (`web/server/src/managed-plan-presentations.ts`). Streamed run-scoped ids
  never match hydrated `${sessionId}-mN` ids, so records carry a
  `clientMessageId` for re-association; forks rewrite ids and drop records
  beyond the sliced transcript.
- Managed attachments live in `session-attachments/<sessionId>/` next to the
  transcript store: UUID-named data file plus JSON metadata, containment
  checks on every path, 25 MiB per file and 100 MiB per turn
  (`web-protocol/fleet-contract` limits), byte-length verification on read,
  and per-session cleanup on session delete.

### Projects and workspace

| Handler export | File path | Behavior |
| --- | --- | --- |
| `handleProjectsGet` | `web/server/src/handlers/projects.ts` | Projects with session counts + per-session project assignment and status |
| `handleProjectsPost` | `web/server/src/handlers/projects.ts` | Registers a directory (path or browse token) as a project |
| `handleProjectPatch` / `handleProjectDelete` | `web/server/src/handlers/projects.ts` | Rename / unregister (status flip, transcripts untouched) |
| `handleProjectSessionFork` | `web/server/src/handlers/projects.ts` | Forks a session's history into another project via the bridge |
| `handleProjectBrowseGet` | `web/server/src/handlers/projects.ts` | Directory picker over opaque, expiring browse tokens |
| `handleWorkspaceTreeGet` | `web/server/src/handlers/workspace-tree.ts` | Bounded read-only file tree of the project root (label only; root stays server-owned) |
| `handleWorkspaceFileGet` | `web/server/src/handlers/workspace-file.ts` | Single-file preview (1 MiB cap, binary detection, containment checks) |
| `handleWorkspaceBrowseGet` | `web/server/src/handlers/workspace-browse.ts` | Gone (410); replaced by `/api/projects/browse` token flow |

Support modules:

- `web/server/src/project-registry.ts` (`ProjectRegistry`) persists
  `fleet-projects.json` in the agent dir: project records
  (uuid `ProjectId`, canonical realpath, status active/unregistered), session
  assignments, and directory tokens. Browse tokens are opaque UUIDs with a
  10-minute TTL; listings cap at 200 directories and hide dot-entries.
  Writes are chained temp-file-then-rename; persistence failures throw a
  retryable user-facing error. The launch directory is auto-registered as
  the initial project on first load.
- `web/server/src/project-request.ts` resolves `?projectId=` to a canonical
  cwd (defaulting to `getPrimeConfig().defaultCwd`) so handlers never trust a
  client-supplied path as a root.
- `web/server/src/workspace-root.ts` picks the default workspace root:
  `PRIME_AGENT_WORKSPACE_ROOT` override, else the nearest `.git` ancestor of
  the server cwd (because Vite runs from `web/app`).
- `web/server/src/workspace-paths.ts` provides symlink-aware containment
  (`resolveContainedWorkspacePath`) mirroring the CLI algorithm;
  `workspace-tree.ts` bounds traversal (depth 10, 100 entries per dir,
  common build dirs ignored) and `workspace-file.ts` caps reads at 1 MiB
  returning `too-large`/`unsupported` statuses instead of content.

### Health

`handleHealthGet` (`web/server/src/handlers/health.ts`) returns liveness,
process uptime, and the kernel readiness snapshot for the requested project
cwd (see the kernel gate in [PrimeBridge](packages--web-server--prime-bridge)).

## Support modules used across handlers

| Name | File path | Description |
| --- | --- | --- |
| `getBridge` / `setBridgeForTests` | `web/server/src/singleton.ts` | `globalThis`-pinned bridge access |
| `getPrimeConfig` | `web/server/src/prime-config.ts` | Auth, models, settings, resource loaders, project registry; recreates itself when an HMR-stale singleton lacks new methods |
| `wrapApiHandler` / `safeErrorMessage` | `web/server/src/wrap-api-handler.ts` | Uniform error handling with path redaction |
| `normalizeSessionListRow` | `web/server/src/session-list.ts` | Normalizes `SessionInfo` vs `SessionSummary` shapes across HMR boundaries |
| `sessionStatus` | `web/server/src/handlers/projects.ts` | running/failed/idle/interrupted from summary fields + live bridge state |

## How a turn flows through the handler layer

```mermaid
sequenceDiagram
    participant R as Route in web/app
    participant C as handleChatPost
    participant BR as PrimeBridge
    participant E as handleChatEventsGet
    participant S as SSE client

    R->>C: POST /api/chat
    C->>C: zod parse + attachment validation
    C->>BR: prompt(sessionId, text)
    BR-->>C: frames via listener
    C-->>R: NDJSON start/delta/tool/done
    Note over E,S: reconnect with Last-Event-ID
    S->>E: GET /api/chat/events
    E->>BR: replaySince(cursor)
    E-->>S: connected + replayed + live frames
```

## Integration points

- [web app](packages--web-app) mounts each export as a thin route; routes add no
  logic.
- [web API reference](api--web-api) documents the REST surface
  consumed by the browser.
- [web-protocol](packages--web-protocol) provides request schemas and response
  types; `fleet-contract.ts` provides `SessionIdSchema`/`ProjectIdSchema` and
  attachment limits.

## Entry points for modification

- Add an endpoint: new module in `handlers/`, export from
  `web/server/src/index.ts`, thin route in `web/app`, zod schema in
  web-protocol, suite in `__tests__/`.
- Change error shape or redaction: `web/server/src/wrap-api-handler.ts`
  (covered by handler tests asserting message bodies).
- Change provider catalog rules: `chat-providers.ts` plus
  `custom-provider-store.ts`; provider tests include OAuth login state
  machines and OCC instance allocation.

## Key source files

| File | Notes |
| --- | --- |
| `web/server/src/handlers/chat.ts` | NDJSON turn stream (244 lines) |
| `web/server/src/handlers/chat-events.ts` | SSE replay (117 lines) |
| `web/server/src/handlers/chat-providers.ts` | Provider catalog + credentials (284 lines) |
| `web/server/src/handlers/chat-providers-oauth.ts` | OAuth login sessions (230 lines) |
| `web/server/src/handlers/chat-settings.ts` | Settings view/patch (140 lines) |
| `web/server/src/handlers/projects.ts` | Project registry endpoints (115 lines) |
| `web/server/src/prime-config.ts` | Config singletons (131 lines) |
| `web/server/src/project-registry.ts` | fleet-projects.json store (372 lines) |
| `web/server/src/managed-attachments.ts` | Attachment storage (162 lines) |
| `web/server/src/custom-provider-store.ts` | models.json writes (180 lines) |
| `web/server/src/wrap-api-handler.ts` | Error wrapping + path redaction |

Tests: 25 suites in `web/server/src/__tests__/` (handler suites for chat,
attachments, providers, OAuth, settings, sessions, discover, project
registry, workspace tree/file/root/browse, managed attachments, pending
dialogs, SSE replay; the largest is the 1581-line event-mapper suite).

Back to [web server](packages--web-server).
