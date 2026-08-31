# Workspace browsing

## Active contributors

- Zachary BENSALEM

## User story

You open the Workspace panel and see the file tree of the project the agent is working in. Click a Markdown file and it renders in a split preview; the artifacts view scopes the same tree to a working directory; and everything you see is exactly what the engine sees, because both read the same canonical project directory through the same containment rules.

## How it works

### Root resolution

The server's workspace root is fixed at startup: `getPrimeConfig()` initializes `defaultCwd` via `resolveDefaultWorkspaceRoot` (`web/server/src/workspace-root.ts`), which honors `PRIME_AGENT_WORKSPACE_ROOT` and otherwise walks up to the nearest `.git`. Each request resolves its own directory with `cwdForRequest` (`web/server/src/project-request.ts`): a `?projectId=` parameter maps through the [project registry](features--projects-and-sessions) to the project's canonical path, otherwise the default root is used. `POST /api/workspace/root` is a deliberate 405 stub — the root cannot be changed per request; new directories become projects instead.

### The tree endpoint

`GET /api/workspace/tree` (`web/server/src/handlers/workspace-tree.ts` → `readWorkspaceTree` in `web/server/src/workspace-tree.ts`) does a bounded, read-only `readdir` walk: dot-entries and a fixed ignore set (`.git`, `.next`, `.tanstack`, `.turbo`, `coverage`, `dist`, `node_modules`, `out`, `test-results`) are skipped, depth caps at 10 levels and 100 entries per directory (overflow reported in `diagnostics`), directories sort first, and symlinks are followed only when they still resolve inside the canonical root. The response returns only a display label for the root (`safePathLabel`) — the canonical path stays server-owned, and every node path is workspace-relative.

### The file endpoint

`GET /api/workspace/file?path=` (`web/server/src/handlers/workspace-file.ts` → `readWorkspaceFile` in `web/server/src/workspace-file.ts`) is strictly read-only — there are no write endpoints; edits happen through the engine's tools, and the panel is a viewer over the engine's output. Resolution goes through `resolveContainedWorkspacePath` (`web/server/src/workspace-paths.ts`): the root is canonicalized first (so macOS `/var` → `/private/var` behaves), containment is checked before and after `realpath`, and escaping paths (absolute escapes, `..`, symlink-out) return 403. A single `open()` handle performs both the size check and the read so they cannot disagree: over the 1 MiB cap the response is `status: "too-large"` with empty content, a NUL byte in the first 8 KiB marks the file binary (`status: "unsupported"`), and `.md`/`.markdown` files get `mediaType: "text/markdown"`.

```mermaid
graph TD
    Q["useWorkspaceTree (react-query, per project)"] -->|"GET /api/workspace/tree?projectId"| T["handleWorkspaceTreeGet"]
    T --> R["cwdForRequest<br/>projectId to canonical cwd"]
    R --> W["readWorkspaceTree<br/>bounded readdir, ignore set, diagnostics"]
    W --> U["WorkspacePanelContent (web/design)"]
    U -->|"select a file"| F["GET /api/workspace/file?path"]
    F --> C["resolveContainedWorkspacePath<br/>canonicalize + containment twice"]
    C --> O["single-handle stat + read<br/>1 MiB cap, binary sniff"]
    O --> P["Markdown preview"]
```

### The project-folder picker

`GET /api/workspace/browse` (`browseWorkspaceDirectories` in `web/server/src/workspace-browse.ts`) intentionally ignores containment — it must let the user leave the current root to pick a new one. It lists immediate child directories (dot-entries skipped, symlinks-to-directories included) with a computed parent, and feeds the open-project-folder dialog, which then registers the chosen directory as a project through `POST /api/projects` (that dialog's in-registry variant, `GET /api/projects/browse`, adds 10-minute directory tokens — see [projects and sessions](features--projects-and-sessions)).

### Panel UI and read consistency

`WorkspacePanelContent` (`web/design/src/components/product/fleet-pi/pi/workspace-panel.tsx`) renders the tree with the beui motion `FileTree`, a resizable split preview (`useWorkspaceSplitLayout`), and a Markdown renderer; selection is controlled from `use-chat-shell-state` (`selectedWorkspacePath`) so panel actions and OpenUI `PanelAction` components can focus a path. The Artifacts panel reuses the same component with a `scopePath` to show only the artifacts directory. There are no file watchers: the tree is a point-in-time readdir kept fresh by the per-project TanStack Query (`useWorkspaceTree` in `web/app/src/lib/pi/chat-queries.ts`), while file reads are self-consistent (one handle for stat + content) and re-resolve symlinks on every request — so what the browser shows never diverges from what the daemon's tools wrote, it just refreshes on demand. The Playwright spec `web/app/playwright/workspace-file-tree.spec.ts` locks down desktop and mobile layouts, keyboard navigation, and the scoped artifacts tree.

## Key modules

| Module | What it does |
| --- | --- |
| `web/server/src/workspace-root.ts` | Default root resolution (`PRIME_AGENT_WORKSPACE_ROOT`, `.git` walk-up), root validation |
| `web/server/src/workspace-paths.ts` | `canonicalizePath`, `getCwdRelativePath`, `resolveContainedWorkspacePath` containment rules |
| `web/server/src/workspace-tree.ts` | Bounded tree walk with ignore set, depth/entry caps, diagnostics |
| `web/server/src/workspace-file.ts` | Read-only file access: containment, 1 MiB cap, binary detection, media types |
| `web/server/src/workspace-browse.ts` | Directory browsing for the project-folder picker (outside-root by design) |
| `web/server/src/handlers/workspace-tree.ts` | `GET /api/workspace/tree` (display-label root only) |
| `web/server/src/handlers/workspace-file.ts` | `GET /api/workspace/file` |
| `web/server/src/handlers/workspace-browse.ts` | `GET /api/workspace/browse` |
| `web/server/src/project-request.ts` | `cwdForRequest`: request → canonical project cwd |
| `web/design/src/components/product/fleet-pi/pi/workspace-panel.tsx` | Tree + split preview panel, scoped views, split layout hook |
| `web/app/src/lib/pi/use-chat-workspace-data.ts` | Tree query wiring, `loadProjectWorkspaceFile`, selection and suggestions |
| `web/app/playwright/workspace-file-tree.spec.ts` | Browser-level coverage: folders, files, keyboard, mobile, artifacts scope |

## Configuration and extension points

- `PRIME_AGENT_WORKSPACE_ROOT` env var overrides root discovery at startup.
- The ignore set, `MAX_DEPTH` (10), `MAX_ENTRIES_PER_DIR` (100), and `WORKSPACE_FILE_MAX_BYTES` (1 MiB) are constants in their modules if a deployment needs different bounds.
- `scopePath`/`scopeLabel` props let any panel reuse the tree component scoped to a subdirectory.
- All paths crossing to the browser are workspace-relative; only `safePathLabel` display strings ever include real path fragments, keeping local filesystem detail out of the client.

## Integration with the rest of the system

The tree is rooted at the same canonical cwd that session creation and the [daemon runtime](packages--web-server--daemon-runtime) use, so the agent and the panel always agree on "the workspace". Workspace-relative paths are the currency of OpenUI `PanelAction` targets ([openui artifacts](features--openui-artifacts)), workspace attachments in the composer, and artifact scoping — all resolved server-side by the handlers listed in [HTTP handlers](packages--web-server--http-handlers) and exposed through [the web API](api--web-api). Client-side state integration is described in [chat state](packages--web-app--chat-state).
