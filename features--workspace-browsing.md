# Workspace browsing

Active contributors: Zachary BENSALEM

The workspace panel lets users browse and preview files of the active project
from the browser, attach workspace files or local uploads to turns, and
reference workspace paths from the composer. All of it is served by bounded,
read-only endpoints in `web/server` that resolve the project directory
server-side and enforce path containment on every request.

## Purpose

Fleet runs one web workspace per project directory. To support that:

- `GET /api/workspace/tree` returns a depth- and width-bounded file tree for a
  project, with a display-only root label.
- `GET /api/workspace/file` previews a single file as text/markdown, refusing
  oversized and binary content.
- Workspace and file reads never take absolute client paths; everything is
  resolved relative to the canonical project directory.
- Attachments (uploads and workspace references) are size-capped and staged
  per session before a turn runs.
- The composer offers workspace path suggestions so users can reference files
  without typing paths.

Directory picking for new projects is a separate flow based on opaque
directory tokens; see [Projects and sessions](features--projects-and-sessions).

## How it works

### Workspace root resolution

`web/server/src/workspace-root.ts` decides which directory the server treats
as the default workspace root:

- `PRIME_AGENT_WORKSPACE_ROOT` env var wins when set.
- Otherwise `resolveDefaultWorkspaceRoot` walks up from the server's
  `process.cwd()` to the nearest directory containing `.git` (a directory or a
  worktree file), falling back to the start directory at filesystem root.
  This matters because the TanStack Start dev server runs from `web/app`,
  which is not a useful default root.
- The root is bound at server start into `prime-config.ts`
  (`getPrimeConfig()` creates the singleton with
  `resolveDefaultWorkspaceRoot(process.cwd())`), and `setDefaultCwd` can
  rebind it. `POST /api/workspace/root` is intentionally disabled at the route
  level (405, "The workspace root is fixed when Fleet starts"); root switching
  happens through projects instead.

Every workspace request resolves its directory through
`cwdForRequest` in `web/server/src/project-request.ts`: a `?projectId=`
parameter maps to the project's canonical path via the registry; without it,
the default cwd is used.

### Tree endpoint

`readWorkspaceTree` in `web/server/src/workspace-tree.ts` builds a
`WorkspaceTreeNode` array (`name`, relative `path`, `type`, optional
`children`):

- Hidden entries (leading `.`) and a fixed ignore set are skipped:
  `.git`, `.next`, `.tanstack`, `.turbo`, `coverage`, `dist`,
  `node_modules`, `out`, `test-results`.
- Bounded traversal: max depth 10, max 100 entries per directory. Overruns are
  reported as diagnostics ("Showing first 100 of N entries"), as are
  unreadable directories.
- Directories sort first, then files, alphabetical within each group.
  Symlinks are stat-ed to decide directory-vs-file; unresolvable symlinks are
  treated as files.
- Recursion into a child directory checks canonicalized containment against
  the root first, so symlinked loops or escapes are pruned instead of
  followed.

The handler (`handlers/workspace-tree.ts`) returns the tree plus
`root: safePathLabel(root)` — the `~`-shortened display label; the canonical
absolute path never leaves the server. The app refetches the tree after
resource install actions (`useResourceInstallRefresh` in
`web/app/src/lib/pi/use-chat-workspace-data.ts`).

### File preview endpoint

`readWorkspaceFile` in `web/server/src/workspace-file.ts`:

- Resolves the client path with `resolveContainedWorkspacePath`
  (`web/server/src/workspace-paths.ts`): the root is canonicalized first
  (macOS `/var` → `/private/var`), `..` and absolute escapes fail closed, and
  the resolved target is `realpath`-checked again so symlinks pointing outside
  the workspace return 403.
- Stat and read share one file handle so the size check matches the content.
- Files above 1 MiB (`WORKSPACE_FILE_MAX_BYTES`) return
  `status: "too-large"` with empty content; buffers containing a NUL byte in
  the first 8 KiB return `status: "unsupported"` (binary).
- Everything else is served as UTF-8 text, `text/markdown` for `.md`
  / `.markdown`, `text/plain` otherwise.

The right-panel UI renders these statuses as notices ("Preview too large",
"Unsupported preview") and renders ok content through the shared Markdown
component.

### FileTree UI

The tree widget is the beui FileTree adopted at
`web/design/src/components/motion/file-tree.tsx`: declarative
`FileTreeFolder`/`FileTreeFile` children are flattened into a single
keyboard-navigable list with motion animations (row enter, branch draw,
shared-layout background), reduced-motion aware.
`web/design/src/components/fleet-pi/pi/workspace-panel.tsx`
(`WorkspacePanelContent`) wires it to the workspace data:

- Supports a `scopePath` that narrows the view to a subtree (used by the
  artifacts panel with the `agent-workspace/artifacts` scope); selections
  outside the scope are cleared.
- Tree/preview split with a draggable resize handle; on narrow screens the
  preview scrolls into view on selection.
- Selecting a file loads the preview via `loadWorkspaceFile`
  (`web/app/src/lib/workspace-file.ts` → `chatClient.getWorkspaceFile` with
  the active project id).
- Diagnostics from the tree response are listed below the tree.
- The panel is registered as the `workspace` right panel in
  `web/design/src/components/fleet-pi/layout/right-panel-registry.tsx`.

### Legacy browse endpoint

`browseWorkspaceDirectories` in `web/server/src/workspace-browse.ts` lists
immediate child directories of any absolute path (deliberately not root-
contained: the old project-folder picker had to leave the current root). Its
HTTP handler (`handlers/workspace-browse.ts`) is now a 410 stub pointing
clients at the opaque-token flow:

> Workspace root switching is disabled; use /api/projects/browse for opaque
> directory tokens.

The `chatClient.browseWorkspace` wrapper still exists for the old contract but
receives the 410 in practice.

### Workspace attachments

Two attachment kinds join a turn (`ChatAttachment` union in
`web/protocol/src/fleet-contract.ts`):

- `kind: "workspace"` — a reference to a workspace-relative path, validated
  by `WorkspaceRelativePathSchema` (no leading `/`, no `..` segments, no NUL,
  backslashes normalized, max 4096 chars). Nothing is uploaded; the server
  just annotates the prompt.
- `kind: "upload"` — bytes staged through the managed attachment store.

Limits are protocol constants: `MAX_ATTACHMENT_BYTES` = 25 MiB per file and
`MAX_TURN_ATTACHMENT_BYTES` = 100 MiB per turn.

**Upload storage** (`web/server/src/managed-attachments.ts`). Files are stored
beside the session store at
`<parent of session dir>/session-attachments/<sessionId>/` (for the default
store that is `~/.prime/agent/session-attachments/<sessionId>/`), computed
from the session transcript path. Each upload gets a UUID `attachmentId`:

- `<id>.<ext>` holds the bytes (written with `wx` so ids never collide),
  `<id>.json` holds metadata (kind, name, mimeType, size, dataFile).
- Filenames are sanitized: control characters stripped, trimmed to 512
  chars, extension limited to `.a-z0-9` with 1-12 chars; MIME types must
  match a basic `type/subtype` pattern.
- Size over 25 MiB is rejected at upload time; every path is containment-
  checked against the session root.

**Upload endpoints** (`web/server/src/handlers/chat-attachments.ts`, mounted
on `/api/chat/session`):

- `POST /api/chat/session` with `multipart/form-data` (`sessionId` + `files`)
  pre-checks the 100 MiB turn limit, resolves (or resumes) the session, then
  writes files with concurrency 8. Any failure rolls back the sibling writes
  of the same request so no unreachable orphans remain; the client gets no
  ids on failure.
- `GET /api/chat/session?sessionId=&attachmentId=` streams the bytes back
  with the stored MIME type, `Content-Disposition: inline`,
  `Cache-Control: private, no-store`, and `X-Content-Type-Options: nosniff`.

**Turn-time handling** (`web/server/src/handlers/chat.ts`). Before the prompt
fires, uploads are validated again (dupes rejected, size must still match
metadata, per-file and per-turn caps re-enforced with 400/413 statuses) and
then folded into the prompt by MIME family:

| MIME | Treatment |
| --- | --- |
| `image/*` | Base64 `ImageContent` passed to the engine alongside the text |
| `text/*`, `application/json` | Inlined as `<attachment name="...">...</attachment>` blocks appended to the message |
| anything else | A `[Attached file: name (mime)]` marker line (bytes not sent) |

Workspace references append `[Workspace attachment: <relativePath>]` markers;
the engine's own tools resolve those paths inside the session cwd. The
composer clears pending attachments after a successful send and when switching
sessions/projects (`shouldClearPendingAttachments` rules in
`web/app/src/lib/pi/pending-attachment-lifecycle.ts`).

Session deletion removes the managed attachment directory
(`deleteManagedAttachmentsForSession` inside `PrimeBridge.deleteSession`).

```mermaid
flowchart TD
    A[File picker / paste in composer] -->|multipart POST /api/chat/session| B[chat-attachments handler]
    B --> C{100 MiB turn cap}
    C -->|over| R1[413]
    C -->|ok| D[storeManagedAttachment per file, 8-way concurrency]
    D --> E["session-attachments/<sessionId>/<id>.json + bytes"]
    E --> F[UploadedAttachment metadata to composer]
    F --> G[POST /api/chat with attachments array]
    G --> H[validateManagedAttachments: dedupe, size, caps]
    H --> I{MIME family}
    I -->|image/*| J[base64 ImageContent]
    I -->|text/* or json| K[inlined attachment block]
    I -->|other| L[marker line]
    J & K & L --> M[prompt + images to engine]
```

### Composer workspace references

`web/app/src/lib/pi/workspace-suggestions.ts` flattens the workspace tree into
`SuggestionItem`s with ids of the form `workspace:<relativePath>`. The input
bar offers them as `@`-style mentions and as an explicit reference list
(`workspaceSuggestions` prop in
`web/design/src/components/fleet-pi/chat/fleet-pi-input-bar-state.tsx`).
Selecting one validates the path back through
`WorkspaceRelativePathSchema` (`workspacePathFromSuggestion`) before it joins
the pending workspace attachments.

### Path navigation helpers

`web/design/src/lib/workspace-path-nav.ts` normalizes paths that arrive from
tool calls or artifacts into panel targets: sandbox prefixes
(`/project/sandbox/repo/`, `/project/`, `/workspace/`, worktree markers) are
stripped, paths are collapsed (`.`/`..` segments), and anything under
`agent-workspace/artifacts` routes to the artifacts panel while the rest goes
to the workspace panel (`resolveWorkspacePanelTarget`,
`resolveWorkspacePathFromToolInput`). `isPathWithinScope` enforces scope
containment in the workspace panel.

## Key source files

| File | Role |
| --- | --- |
| `web/server/src/workspace-root.ts` | Default root resolution, env override, root validation |
| `web/server/src/workspace-tree.ts` | Bounded read-only tree builder |
| `web/server/src/workspace-file.ts` | File preview with size/binary gates |
| `web/server/src/workspace-paths.ts` | Canonicalization + containment resolution |
| `web/server/src/workspace-browse.ts` | Legacy absolute-path directory listing |
| `web/server/src/project-request.ts` | `projectId` → canonical cwd resolution |
| `web/server/src/handlers/workspace-tree.ts` | Tree GET handler |
| `web/server/src/handlers/workspace-file.ts` | File GET handler |
| `web/server/src/handlers/workspace-browse.ts` | 410 stub redirecting to project browse |
| `web/server/src/managed-attachments.ts` | Upload store, validation, caps |
| `web/server/src/handlers/chat-attachments.ts` | Upload POST / download GET |
| `web/server/src/handlers/chat.ts` | Attachment folding into turn prompts |
| `web/protocol/src/fleet-contract.ts` | Attachment schemas, 25/100 MiB constants, path schema |
| `web/design/src/components/motion/file-tree.tsx` | Animated FileTree primitive |
| `web/design/src/components/fleet-pi/pi/workspace-panel.tsx` | Workspace panel (tree + preview) |
| `web/design/src/lib/workspace-path-nav.ts` | Tool/artifact path normalization |
| `web/app/src/lib/pi/workspace-suggestions.ts` | Composer workspace reference suggestions |
| `web/app/src/lib/pi/use-chat-workspace-data.ts` | Panel data wiring, attachment state |
| `web/app/src/routes/api/workspace/root.ts` | 405 guard on root switching |

## Edge cases and gaps

- The tree is a snapshot with no file watching; it refreshes on manual panel
  refresh and after resource-install tool turns only. Files created mid-turn
  by other means won't show until refetch.
- Directory listings cap at 100 entries and depth 10 with diagnostics, not
  pagination, so very large monorepos are partially represented by design.
- `GET /api/workspace/browse` is gone (410) but the client wrapper and
  protocol types remain for wire compatibility.
- The 1 MiB preview limit and NUL-byte binary heuristic mean some legitimate
  text files (huge logs, UTF content with stray NULs) preview as
  unsupported/too-large; attachments are not subject to the preview limit.
- Non-image, non-text uploads contribute to the turn size budget but only a
  marker line reaches the model; their bytes stay in the session attachment
  directory until the session is deleted.
- Workspace references are prompt annotations, not content: the engine sees
  only the `[Workspace attachment: path]` line and must open the file with its
  own tools.

## Related pages

- [Projects and sessions](features--projects-and-sessions) — project registry and directory tokens
- [Web API](api--web-api) — endpoint reference
- [Web protocol](packages--web-protocol) — contract types and schemas
- [Streaming chat](features--streaming-chat) — turn lifecycle attachments join
- [Security](security) — path exposure policy
