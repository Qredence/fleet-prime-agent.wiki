# Projects and sessions

Active contributors: Zachary BENSALEM

Fleet groups chat sessions under projects. A project is a registered directory on
the local machine; sessions are pinned to a project through a persisted
assignment map, and each session's conversation lives in an engine JSONL
transcript under the Prime Agent session store. This page covers the server-side
project registry, the session lifecycle endpoints, and the sidebar that ties them
together.

## Purpose

Prime Agent knows sessions, not projects: every session has a `cwd` and a
transcript file. Fleet adds the project layer on top so the web UI can present
multiple repositories or workspaces side by side:

- One `ProjectRegistry` maps directories to opaque `ProjectId` values and tracks
  which sessions belong to which project.
- HTTP handlers expose list/create/rename/delete for projects, plus
  create/resume/rename/delete/fork for sessions.
- The sidebar renders sessions grouped per project, with a directory browser for
  registering new projects and a fork dialog for moving a conversation between
  projects.

The browser never learns real filesystem paths for projects. Paths are
canonicalized server-side, surfaced only as display labels (with `~`
shortening), and project creation accepts an opaque directory token from the
server-driven browse endpoint. See [Security](security) for the path
exposure policy.

## How it works

### The project registry

`ProjectRegistry` lives in `web/server/src/project-registry.ts` and persists to
`<agentDir>/fleet-projects.json` (agentDir is `~/.prime/agent/` from the
pinned engine's `getAgentDir()`). The file holds:

```json
{
  "version": 1,
  "projects": [
    {
      "projectId": "<uuid>",
      "name": "prime-agent",
      "canonicalPath": "/abs/path/to/repo",
      "createdAt": "...",
      "updatedAt": "...",
      "status": "active"
    }
  ],
  "sessionAssignments": { "<sessionId>": "<projectId>" }
}
```

Behavior worth knowing:

- **Bootstrap on first load.** The server's resolved startup directory becomes
  the first project automatically. A missing or corrupt registry file is
  recoverable: loading re-creates the initial project from `initialCwd`.
- **Canonical paths.** Registration runs `realpath` + `stat` and rejects
  non-directories. Duplicate registrations of the same canonical path reactivate
  the existing record instead of creating a second project.
- **Unregister is a soft delete.** Deleting a project sets
  `status: "unregistered"`; the record and its session assignments stay in the
  file, but `list()` filters to active projects only.
- **Atomic write chain.** Every mutation serializes through a single
  `#writeChain` promise. Writes go to a `.tmp` file named with PID + UUID, then
  `rename` over `fleet-projects.json`. A failed write leaves the in-memory map
  rolled back (session assignment restores the previous value).
- **Session assignment resolution.** `projectIdForSession(sessionId, cwd)`
  prefers the persisted assignment when that project is still active; otherwise
  it resolves the session's cwd to a project and persists that assignment. This
  is how engine sessions created outside Fleet (or before a project existed) get
  picked up by the registry.

### Directory browse tokens

The "new project" dialog never sends a free-form path to the server by default.
Instead the registry hands out short-lived directory tokens:

- `browse({ path?, token? })` lists child directories of a path (hidden
  entries skipped, symlinks followed to detect directories), capped at 200
  entries. Each entry, the current directory, and the parent directory each get
  a fresh random UUID token.
- Tokens map to a canonical path plus `expiresAt` = now + 10 minutes
  (`TOKEN_TTL_MS`). Expired or unknown tokens raise "Directory token expired".
- `resolveDirectoryInput({ path?, directoryToken? })` is used by project
  creation: either a valid token or an explicit absolute path. Tokens are
  in-memory only; they vanish on server restart, which simply forces a
  re-browse.

```mermaid
sequenceDiagram
    participant Sidebar as Session sidebar
    participant API as GET /api/projects/browse
    participant Reg as ProjectRegistry
    participant Create as POST /api/projects

    Sidebar->>API: open dialog, browse {}
    API->>Reg: browse({ path: initialCwd })
    Reg-->>Sidebar: pathLabel, directoryToken, parentToken, entries[]
    Sidebar->>API: browse { token: child entry token }
    API->>Reg: browse({ token })
    Reg->>Reg: validate TTL (10 min), mint new tokens
    Reg-->>Sidebar: deeper listing
    Sidebar->>Create: { directoryToken, name }
    Create->>Reg: resolveDirectoryInput -> register(canonicalPath)
    Reg->>Reg: persist fleet-projects.json (tmp + rename)
    Reg-->>Create: ProjectSummary
    Create-->>Sidebar: 201 { project }
```

Path labels shown in the UI come from `safePathLabel`: home-relative paths are
rendered with `~`, and paths deeper than three segments collapse to
`…/last/two/segments`.

### Handlers

`web/server/src/handlers/projects.ts` wraps the registry behind HTTP:

| Route | Handler | Effect |
| --- | --- | --- |
| `GET /api/projects` | `handleProjectsGet` | Lists active projects with session counts, plus all sessions with `projectId`, status, redacted title |
| `POST /api/projects` | `handleProjectsPost` | Registers from `directoryToken` or `path` (201) |
| `PATCH /api/projects?projectId=` | `handleProjectPatch` | Renames a project |
| `DELETE /api/projects?projectId=` | `handleProjectDelete` | Unregisters (soft delete) |
| `GET /api/projects/browse` | `handleProjectBrowseGet` | Directory listing by `path` or `token` |
| `POST /api/projects/fork` | `handleProjectSessionFork` | Forks a session transcript into a target project (201) |

Session status reported in listings is computed by `sessionStatus()` in the same
file: `running` when the bridge session, engine session, or `activity` flag says
streaming/working; `failed` on a crash state; `idle` for live or active
sessions; `interrupted` for everything else.

Titles in `GET /api/projects` pass through `redactSessionLabelSecrets`
(`web/protocol/src/session-label.ts`) so credential-shaped values never reach
browser chrome.

### Session listing across HMR

Engine session rows arrive in two shapes. A pre-upgrade global bridge (left over
from Vite SSR HMR) returns `SessionInfo` with `id`/`name`/`Date` fields; the
daemon-backed bridge returns `SessionSummary` with
`sessionId`/`sessionName`/ISO strings. `normalizeSessionListRow` in
`web/server/src/session-list.ts` unifies both into `NormalizedSessionListRow`
(sessionId, cwd, title, ISO timestamps, messageCount, firstMessage) and throws
on rows missing `sessionId` or `cwd`. All listing handlers go through this
normalizer, so the browser sees one shape regardless of which generation of
bridge instance answers. See [PrimeBridge](packages--web-server--prime-bridge)
for the singleton/HMR story.

### Session create, resume, rename, delete, fork

| Endpoint | Handler | Notes |
| --- | --- | --- |
| `POST /api/chat/new` | `handleChatNewPost` | Resolves `projectId` from body, then the registry's project for the default cwd, then registers the default cwd as a project. Fires kernel prewarm in the background, creates the bridge session, applies optional `model` + `thinkingLevel` |
| `POST /api/chat/resume` | `handleChatResumePost` | Resumes by `sessionId`, hydrates messages + presentation; 404 when unknown. Passing a `projectId` that differs from the session's current project triggers a fork instead of a move |
| `GET /api/chat/session` | `handleChatSessionGet` | Live-session lookup first, cold resume second; returns messages, plan presentations, and the session presentation |
| `GET /api/chat/sessions` | `handleChatSessionsGet` | Normalized session list with per-session project assignment; optional `?projectId=` filter |
| `PATCH /api/chat/sessions` | `handleChatSessionRenamePatch` | Renames the live session; resumes it first if not loaded. Title capped at 200 chars |
| `DELETE /api/chat/sessions` | `handleChatSessionDelete` | Deletes the transcript, bridge state, managed attachments, plan presentations, and clears the project assignment |

Resume is path-validated inside the bridge: `resumeSessionByPath` opens the
JSONL transcript with the engine's `SessionManager`, reads its stored `cwd`,
and refuses any transcript whose directory does not match
`sessionDirectoryForCwd(cwd)` for that cwd. That keeps Fleet from loading
transcripts outside the configured session store.

Forking has two forms:

- **In-session fork from a message** (branch picker / slash flow) creates a new
  transcript in the same project from a selected tree entry, carrying the
  source model, thinking level, and service tier over (skipping the engine's
  `unknown/unknown` placeholder model, which would make `setModel` throw).
- **Cross-project fork** via `POST /api/projects/fork` or resume-with-different-
  projectId calls `forkSessionIntoProject`: the engine's
  `SessionManager.forkFrom` copies the full persisted history into the target
  project's session directory (target cwd), then the bridge re-applies model,
  thinking level, service tier, and copies plan presentations and the session
  presentation into the fork.

Deleting a session terminates its daemon worker first, deletes the persisted
transcript through the engine (`deleteSessionFile` / `deleteSavedSession`),
drains ring buffers and pending dialogs, removes managed attachments and plan
presentations, and finally unassigns it from any project.

### Where transcripts live

`sessionDirectoryForCwd` in `web/server/src/daemon-runtime.ts` resolves the
session store with the same precedence as the CLI:

1. `PRIME_AGENT_SESSION_DIR` or `PRIME_AGENT_CODING_AGENT_SESSION_DIR` env var
   (resolved against the session's cwd; `~` expanded).
2. A per-cwd session dir from engine settings (`getSessionDir()`).
3. Default: `<agentDir>/sessions`, i.e. `~/.prime/agent/sessions`.

Each session is one JSONL file named `<sessionId>.jsonl` in that directory.
Message hydration for cold sessions (`PrimeBridge.getMessages` →
`#loadColdMessages`) opens the transcript directly and builds the message list
from it, so history survives restarts of both the server and the daemon.

### Sidebar UX

`web/design/src/components/fleet-pi/session-sidebar.tsx` renders the project
tree:

- Projects are sorted by latest session activity
  (`sortProjectsByActivity` in `session-sidebar-model.ts`), each expanded to at
  most 5 sessions (`INITIAL_SESSION_COUNT`) with Show more/Show less toggles;
  the active session is always kept visible. Expanded-project state persists to
  `localStorage` under `fleet-prime:v1:sidebar-expanded-projects`.
- Sessions without a project land in an "Unassigned" folder. When search is
  active, results group by Today/Yesterday/Earlier instead.
- The project creation dialog embeds a directory browser fed by
  `GET /api/projects/browse`: opening the dialog loads the initial listing,
  each listed directory is selectable via its token, and the parent token
  navigates up. Submission sends the token (preferred) or a typed absolute
  path to `POST /api/projects`.
- Per-session context menu offers Rename, Delete, and "Fork into project"
  (only when more than one project exists). The fork dialog picks a target
  project and calls `POST /api/projects/fork`.
- Session search labels include the project name, status, and message count as
  metadata, and titles are the server-redacted labels.

The app-level glue lives in
`web/app/src/lib/pi/use-chat-workspace-data.ts`, which owns `activeProjectId`,
project selection (switching to a project resumes its most recent session),
and the create/rename/unregister/browse/fork callbacks that wrap `chatClient`.

## Key source files

| File | Role |
| --- | --- |
| `web/server/src/project-registry.ts` | ProjectRegistry: persistence, tokens, path labels, session assignments |
| `web/server/src/session-list.ts` | `normalizeSessionListRow` bridging `SessionInfo` vs `SessionSummary` |
| `web/server/src/handlers/projects.ts` | Project list/create/patch/delete/browse/fork + `sessionStatus` |
| `web/server/src/handlers/chat-new.ts` | New session creation with project resolution |
| `web/server/src/handlers/chat-resume.ts` | Resume by session id with hydration |
| `web/server/src/handlers/chat-session.ts` | Single session GET (live or cold) |
| `web/server/src/handlers/chat-sessions.ts` | Session listing with project filter |
| `web/server/src/handlers/chat-session-mutations.ts` | Rename and delete endpoints |
| `web/server/src/daemon-runtime.ts` | `sessionDirectoryForCwd` transcript store resolution |
| `web/server/src/prime-bridge.ts` | Session lifecycle, resume path validation, fork implementations |
| `web/protocol/src/fleet-contract.ts` | `ProjectId`/`SessionId` schemas, project request/response zod schemas |
| `web/protocol/src/session-label.ts` | `redactSessionLabelSecrets` for titles |
| `web/design/src/components/fleet-pi/session-sidebar.tsx` | Sidebar: grouping, directory browser, fork picker |
| `web/design/src/components/fleet-pi/session-sidebar-model.ts` | Session/project sorting and visibility rules |
| `web/app/src/lib/pi/use-chat-workspace-data.ts` | Project selection and sidebar callbacks in the app shell |
| `web/app/src/lib/pi/chat-client.ts` | Typed fetch wrappers for the project/session endpoints |

## Edge cases and gaps

- Directory tokens are in-memory and expire after 10 minutes; a server restart
  (or HMR recreation) invalidates every token issued so far, so an open browse
  dialog can fail with "Directory token expired" and must reload.
- `unregister` never deletes `fleet-projects.json` records, so re-registering
  the same directory reactivates the old record (same `projectId`, restored
  assignments).
- Resume with a mismatched `projectId` silently forks instead of reassigning;
  the original session keeps its old project.
- `GET /api/projects` computes session counts from the assignment map, which is
  only as complete as the sessions the engine lister returned; transcripts in a
  store outside `sessionDirectoryForCwd` resolution are not listed at all.
- Titles fall back to `firstMessage`, then the first 8 chars of the session id;
  both pass through secret redaction, which can replace credential-shaped
  substrings with `[redacted]`.
- The session list normalization tolerates the HMR shape mismatch but still
  throws on rows missing `sessionId` or `cwd`, surfacing as a handler error
  rather than a skipped row.

## Related pages

- [Web API](api--web-api) — full endpoint reference
- [Web protocol](packages--web-protocol) — contract types and schemas
- [PrimeBridge](packages--web-server--prime-bridge) — session registry internals
- [Streaming chat](features--streaming-chat) — turn lifecycle once a session is open
- [Security](security) — path exposure and secret handling
