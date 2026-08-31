# Projects and sessions

## Active contributors

- Zachary BENSALEM

## User story

You launch Fleet inside a repository; that directory is already a project, and every conversation you start belongs to a project. From the session sidebar you switch projects, resume an old conversation, fork one session into another project, rename it, or delete it — and after a page reload (or a server restart) the same sessions come back, because transcripts live in the engine's session store and project metadata in a server-side registry.

![Fleet Prime web app — project sidebar](images/web-app-workspace.png)

## How it works

### The project model

A project is a local directory known to the web server. `ProjectRegistry` (`web/server/src/project-registry.ts`) persists a version-1 JSON document at `~/.prime/agent/fleet-projects.json` containing `projects` and a `sessionAssignments` map (session id → project id). Each record carries a random `projectId`, a display name (defaults to the directory basename), a `canonicalPath` produced by `realpath`, timestamps, and a status of `active` or `unregistered` — unregistering is soft, so re-registering the same path revives the original record. On first load the launch directory is registered automatically if it is not already present. Writes go through a serialized tmp-file + rename chain, and persistence failures surface as retryable user-facing errors ("Could not save the project registration").

The "new project" dialog never sends raw arbitrary paths: `GET /api/projects/browse` returns child directories of a browsed path, each with a 10-minute `directoryToken` (max 200 entries, dot-directories skipped), and `POST /api/projects` resolves the request through `resolveDirectoryInput` (token or absolute path). HTTP surface: `GET`/`POST`/`PATCH`/`DELETE /api/projects`, `POST /api/projects/fork`, `GET /api/projects/browse`, all implemented in `web/server/src/handlers/projects.ts` and mounted by TanStack Start routes under `web/app/src/routes/api/projects/`.

### Session lifecycle

- **Create** — `POST /api/chat/new` (`web/server/src/handlers/chat-new.ts`) resolves (or registers) the project for the current workspace root, then asks [prime-bridge](packages--web-server--prime-bridge) `createSession` for a connection. The bridge's [daemon runtime](packages--web-server--daemon-runtime) sends a `create` request to the shared Prime daemon with `lifecycle: "resident"` and a runtime config (`cwd`, `agentDir`, `sessionDir`, thinking level, optional OpenUI system prompt); the daemon spawns the worker and returns a `SessionSummary`.
- **List** — `GET /api/chat/sessions` and `GET /api/projects` both call `listDaemonSessions`, which asks the daemon to list every session in the configured store (`all: true` plus the resolved `sessionDir`). Rows are normalized by `normalizeSessionListRow` (`web/server/src/session-list.ts`) because the two upstream shapes differ (`SessionInfo` uses `id`/`name`/`Date`, the daemon returns `sessionId`/`sessionName`/ISO strings). Titles fall back to the first message, then the first 8 characters of the session id; `GET /api/projects` additionally passes titles through `redactSessionLabelSecrets` (`web/protocol/src/session-label.ts`). Status is derived per row in `sessionStatus`: `running`, `idle`, `interrupted`, or `failed`.
- **Resume** — `GET /api/chat/session?sessionId=` and `POST /api/chat/resume` both funnel into `resumeSessionById`. A live session is reused as-is; otherwise the daemon catalog supplies the transcript path and `resumeSessionByPath` reopens it — after checking the transcript lives inside the configured session store and rejecting transcripts the runtime cannot resume (they surface as the handlers' 404 branch, not a 500).
- **Rename** — `PATCH /api/chat/sessions` updates the display name on the live connection (`setSessionName`).
- **Delete** — `DELETE /api/chat/sessions` runs `deleteSession`: abort the turn, cancel pending dialogs, kill the daemon worker (`terminate`), delete the persisted transcript through the daemon catalog, then remove the managed sidecars (attachments, plan presentations) and unassign the session from its project. A listed-but-unresumable session is still deletable through the daemon-only catalog path.
- **Fork** — two flows. The `/fork` and `/clone` slash commands branch the current session at a tree entry (`forkSession`): a side `SessionManager` materializes the branched transcript, the daemon becomes its sole writer, and the fork inherits model, thinking level, and service tier (skipping the engine's `unknown/unknown` placeholder model). Cross-project forks (`POST /api/projects/fork`) use `SessionManager.forkFrom` to write the forked transcript into the target project's own session directory, then copy the plan-presentation sidecar and presentation records across.

### Workspace binding and the daemon

`sessionDirectoryForCwd(cwd)` (`web/server/src/daemon-runtime.ts`) resolves the one effective session store: `PRIME_AGENT_SESSION_DIR` or `PRIME_AGENT_CODING_AGENT_SESSION_DIR` from the environment, else the cwd-scoped settings' session directory, else `~/.prime/agent/sessions`. It is passed explicitly to the daemon's `create`/`list` calls so a daemon that was once started with a private `--session-dir` cannot leak those sessions into Fleet. Every live session is a `BridgeSession` keyed by its persisted id; the daemon is the sole active writer, and because the daemon protocol fixes `appendSystemPrompt` at worker creation, the bridge wraps the connection in a reconfigurable proxy that reopens the same persisted session between turns when the OpenUI prompt state changes.

```mermaid
sequenceDiagram
    participant UI as Session sidebar
    participant R as API routes (web/app)
    participant H as Handlers (web/server)
    participant B as PrimeBridge
    participant D as Prime daemon
    UI->>R: POST /api/chat/new
    R->>H: handleChatNewPost
    H->>B: createSession(cwd, projectId)
    B->>D: create (lifecycle resident, sessionDir)
    D-->>B: SessionSummary (sessionId, sessionFile)
    B->>B: registerConnection — bind UI, subscribe, cache
    B-->>H: BridgeSession
    H-->>UI: session + messages + presentation
    UI->>R: POST /api/chat/resume (sessionId)
    R->>H: handleChatResumePost
    H->>B: resumeSessionById
    B->>D: list (all, sessionDir)
    D-->>B: SessionSummary rows
    B->>D: create with sessionPath (reopen transcript)
    B-->>H: BridgeSession (reused or resumed)
    H-->>UI: session + messages + planPresentations + presentation
```

### Client state and cross-page persistence

The sidebar (`web/design/src/components/product/fleet-pi/session-sidebar/`, reducer in `state.ts`) renders projects and their sessions from `useChatWorkspaceData` (`web/app/src/lib/pi/use-chat-workspace-data.ts`), which wraps TanStack Query hooks from [chat-queries](packages--web-app--chat-state) (`useChatProjects`, project-scoped queries) and the [api client](packages--web-app--api-client). Selecting a project resumes its most recently updated session; starting a session in another project clears pending attachments when the workspace changes. The active `{ sessionId, projectId }` pair is written to `localStorage` under `fleet-prime:v1:chat-session` (`use-chat-storage.ts`, validated with `ChatSessionMetadataSchema`, with a legacy `fleet-prime:v1:chat-sessions` fallback), so a page reload resumes where the user left off — and because the transcripts themselves live in the engine's JSONL store, sessions survive server restarts too.

## Key modules

| Module | What it does |
| --- | --- |
| `web/server/src/project-registry.ts` | `ProjectRegistry`: projects, session assignments, directory tokens; persisted at `~/.prime/agent/fleet-projects.json` |
| `web/server/src/handlers/projects.ts` | Project CRUD, browse, cross-project fork; shared `sessionStatus` derivation |
| `web/server/src/daemon-runtime.ts` | Daemon spawn/attach, `sessionDirectoryForCwd`, `listDaemonSessions`, `deleteDaemonSavedSession` |
| `web/server/src/prime-bridge.ts` | `PrimeBridge`: create/resume/fork/delete session flows, live session map, reconfigurable connections |
| `web/server/src/session-list.ts` | `normalizeSessionListRow`: one row shape across `SessionInfo`/`SessionSummary` |
| `web/server/src/session-commands.ts` | Parses backend slash commands (`/compact`, `/refine`, `/goal`, `/autonomous`) the engine executes itself |
| `web/server/src/handlers/chat-new.ts` | Session creation: resolve/register project, prewarm kernel, create bridge session |
| `web/server/src/handlers/chat-session.ts` | `GET /api/chat/session`: eager-load messages, plan presentations, presentation |
| `web/server/src/handlers/chat-sessions.ts` | `GET /api/chat/sessions`: project-filtered session list |
| `web/server/src/handlers/chat-session-mutations.ts` | `PATCH`/`DELETE /api/chat/sessions`: rename and delete |
| `web/protocol/src/session-label.ts` | `redactSessionLabelSecrets`: strips credential-shaped values from sidebar labels |
| `web/app/src/lib/pi/use-chat-workspace-data.ts` | Client orchestration: projects, sessions, resume/delete/fork, attachment lifecycle |
| `web/app/src/lib/pi/use-chat-storage.ts` | localStorage persistence of the active session/project metadata |
| `web/design/src/components/product/fleet-pi/session-sidebar/` | Sidebar UI: project list, create dialog with directory browser, rename/delete/fork dialogs |

## Configuration and extension points

- `PRIME_AGENT_SESSION_DIR` / `PRIME_AGENT_CODING_AGENT_SESSION_DIR` env vars override the session store; the cwd-scoped settings file can set one too.
- The registry lives next to the engine state (`getPrimeConfig().agentDir`); its persistence layer is injectable for tests.
- `PrimeBridge` accepts `connectionFactory`, `sessionLister`, and `sessionFileDeleter` test seams; production always uses the shared daemon.
- Project rename, unregister, and fork endpoints are all idempotent JSON APIs under `/api/projects`, ready for reuse by any client that speaks [the web API](api--web-api).

## Integration with the rest of the system

Sessions are the unit everything else attaches to: streaming frames ([streaming chat](features--streaming-chat)), tool cards ([tool cards](features--tool-cards)), plan and artifact sidecars ([session presentation](features--session-presentation)), and the [workspace browsing](features--workspace-browsing) panel all key off `sessionId` and the project's canonical cwd. The bridge is documented in [prime-bridge](packages--web-server--prime-bridge), the daemon plumbing in [daemon-runtime](packages--web-server--daemon-runtime), and the full handler list in [HTTP handlers](packages--web-server--http-handlers). Fork/delete also clean up [managed kernels](features--managed-kernels)-adjacent sidecars (plan presentations) via `web/server/src/managed-plan-presentations.ts`.
