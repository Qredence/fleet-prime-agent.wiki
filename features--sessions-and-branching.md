# Sessions and branching

Active contributors: Mario Zechner, kt, Zachary BENSALEM

Sessions are the engine's JSONL transcripts, owned by `SessionManager` in
`packages/coding-agent/src/core/session-manager.ts`; the Fleet adapter adds
project assignment, a browser sidebar, and durable sidecars. The bridge-level
view of this page is [web-server](packages--web-server).

## JSONL transcripts

Each session is one append-only file under `~/.prime/agent/sessions/`
(`getSessionsDir` in `packages/coding-agent/src/config.ts`; override via
env). The first line is a header (`SessionHeader`: id, timestamp, cwd,
optional `parentSession` and `rlmDepth`, git context); subsequent lines are
entries — `message`, `model_change`, `thinking_level_change`,
`service_tier_change`, `compaction`, `branch_summary`, labels, and custom
entries — each with an id, `parentId`, and timestamp, forming the branch tree
that `/tree`, fork, and resume navigate.

The engine defers writes until the first assistant message (anti
dangling-draft guard); the web bridge calls `materializeSessionFile()` +
`flushNow()` right after create/fork so `GET /api/chat/sessions` and cold
resume across server restarts find the header immediately.

## Resume

- **List**: `GET /api/chat/sessions` (`web/server/src/handlers/
  chat-sessions.ts`) walks all transcripts (`SessionManager.listAll`),
  deriving titles (name, else first message, else id prefix), counts, status
  (`running` when live and streaming, `failed` on crash state, `idle` for
  live, `interrupted` otherwise), and project ids.
- **Load/resume**: `POST /api/chat/resume` or `GET /api/chat/session`
  resolves the session through `PrimeBridge.resumeSessionById` — reuse the
  live instance if present, otherwise open the JSONL with
  `SessionManager.openAsync` and register it like a fresh session. The
  response carries `{session, messages, planPresentations, presentation}`;
  message hydration assigns positional `${sessionId}-m${index}` ids and
  rejoins persisted tool results to their calls by `toolCallId`
  (`toChatMessagesFromAgentMessages` in `web/server/src/event-mapper.ts`).
- **Client pick-up**: `use-pi-chat.ts` restores the last-open session from
  `localStorage` (`fleet-prime:v1:chat-session` via
  `use-chat-storage.ts`) on boot; the SSE channel replays anything that
  happened while the tab was closed.

## Fork and branch

Forking branches at a transcript entry into a NEW live session while the
source keeps running:

```mermaid
flowchart LR
    A[POST /api/chat/command<br/>command: fork] --> B[PrimeBridge.forkSession]
    B --> C{position}
    C -- before user msg --> D[target = parent entry<br/>selectedText = message text]
    C -- at / clone leaf --> E[target = current leaf]
    D --> F[side SessionManager.createBranchedSession]
    E --> F
    F --> G[new JSONL + registered BridgeSession]
    G --> H[copied model/thinking/tier,<br/>copied plan presentations]
```

Key details from `prime-bridge.ts` `forkSession`:

- The branch is computed on a *side* `SessionManager` opened over the same
  file, because `createBranchedSession` re-ids its manager in place.
- The source file is flushed first so the side manager sees pre-assistant
  entries.
- `/fork` before the first user message starts an empty session parented on
  the source (preserving `rlmDepth`).
- Forks inherit model, thinking level, service tier, and OpenUI prompt mode;
  plan presentation records are copied with `${forkId}-mN` id rewrites
  (`copyManagedPlanPresentationsForFork`).
- `forkSessionIntoProject` (`POST /api/projects/fork`) does the same across
  registered projects using `SessionManager.forkFrom`, then copies the whole
  presentation snapshot.

Branch navigation (`/tree <entry-id>` -> `navigateTree`) and compaction both
rewrite the transcript prefix, which would silently rebind positional
message ids — so managed plan presentations are deleted in those cases, and
the client refetches after any `agent_settled`.

## Session sidebar

`web/design/src/components/fleet-pi/session-sidebar.tsx` renders projects
with nested sessions, backed by a typed reducer (`session-sidebar-model.ts`):
sessions sorted by `updatedAt`, five visible per project unless expanded
(active session always kept visible), projects ordered by latest session
activity. Actions map to REST: rename/delete sessions (`PATCH`/`DELETE`
`/api/chat/sessions`), create/rename/unregister projects (`/api/projects`),
directory browsing with 10-minute tokens (`/api/projects/browse`), and
fork-into-project (`forkTarget` state). Titles pass through
`redactSessionLabelSecrets`.

## Multi-project workspace navigation

`ProjectRegistry` (`web/server/src/project-registry.ts`) persists
`~/.prime/agent/fleet-projects.json` (`projects` + `sessionAssignments`,
atomic writes). Projects are canonical directories (realpath'd); the launch
directory auto-registers. Sessions are assigned to projects explicitly
(`assignSession`) or inferred from cwd, so listing filters per project.
`GET /api/chat/new` accepts a projectId and creates the session under that
project's canonical path; `switchProject` in `use-pi-chat.ts` swaps the
active session metadata without touching running streams elsewhere.

## Attachments persistence

Uploads are Fleet-managed sidecars, not transcript content until sent:

- `POST /api/chat/session` (multipart) stores files under
  `<sessions-parent>/session-attachments/<sessionId>/<uuid><ext>` plus a
  sibling `<uuid>.json` metadata record validated by
  `UploadedAttachmentSchema`. Limits: 25 MiB per file, 100 MiB per turn;
  writes are exclusive-create with sanitized names and containment checks;
  a failed write rolls back its siblings.
- On send, image attachments become base64 `ImageContent`s on the prompt;
  text/JSON become inline `<attachment>` blocks; other types are referenced
  by name/MIME. Records stay downloadable via
  `GET /api/chat/session?attachmentId=` until session deletion removes the
  directory (`deleteManagedAttachmentsForSession`).

Two more sidecars live next to transcripts: plan presentations
(`<...>/session-plan-presentations/<sessionId>/presentations.json`) and the
Prime Agent presentation (`presentation.json` inside the session artifact
dir), both covered in [streaming chat](features--streaming-chat) and
[web-server](packages--web-server).

Related pages: [slash commands](features--slash-commands) for `/fork`, `/clone`,
`/tree` UX, [tool cards](features--tool-cards) for how hydrated tool results render,
and [agent-message](primitives--agent-message).
