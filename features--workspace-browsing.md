# Workspace browsing

Active contributors: Zachary BENSALEM

## Purpose

Fleet lets the browser inspect the active project's directory tree and read
contained text files. The server resolves the project-owned cwd and enforces
path containment before any file is returned.

## Server path

`web/server/src/workspace-root.ts` resolves the launch root from
`PRIME_AGENT_WORKSPACE_ROOT`, the nearest Git ancestor, or the process cwd.
`web/server/src/project-request.ts` maps a request's opaque project ID to its
server-owned cwd.

`web/server/src/workspace-tree.ts` builds a bounded tree with diagnostics.
`web/server/src/workspace-file.ts` reads one contained file with a one-megabyte
limit. `web/server/src/workspace-paths.ts` canonicalizes paths and rejects
absolute paths or `..` escapes. The legacy browse/root endpoints are disabled;
project directory selection uses `web/server/src/project-registry.ts`.

## Client and panel

`web/app/src/lib/pi/chat-client.ts` exposes tree, file, and project-browse
methods. `web/app/src/lib/pi/chat-queries.ts` caches the tree by project.
`web/app/src/lib/pi/chat-queries.ts` caches the tree by project.
`web/design/src/components/product/fleet-pi/pi/workspace-panel.tsx` renders
nodes and a selected preview.
`web/design/src/components/product/fleet-pi/pi/resource-helpers.ts` reuses the
tree to expose workspace skill files in the Resources panel.
```mermaid
graph TD
    Panel["Workspace panel"] --> Query["useWorkspaceTree"]
    Query --> Client["chatClient"]
    Client --> Handler["workspace-tree / workspace-file"]
    Handler --> Root["project-owned cwd"]
    Root --> Guard["resolveContainedWorkspacePath"]
    Guard --> Data["tree or file response"]
```

## Entry points for modification

Change limits and containment in the server path helpers first, then update
protocol schemas and panel behavior. Add tests for symlinks, dot directories,
oversize files, missing paths, and cross-project requests.

## Key source files

| File | Purpose |
| --- | --- |
| `web/server/src/workspace-root.ts` | Default workspace root |
| `web/server/src/project-request.ts` | Project ID to cwd resolution |
| `web/server/src/workspace-paths.ts` | Canonical path and containment checks |
| `web/server/src/workspace-tree.ts` | Tree generation |
| `web/server/src/workspace-file.ts` | Bounded file reads |
| `web/server/src/handlers/workspace-tree.ts` | Tree endpoint |
| `web/server/src/handlers/workspace-file.ts` | File endpoint |
| `web/app/src/lib/pi/chat-client.ts` | Browser API methods |
| `web/design/src/components/product/fleet-pi/pi/workspace-panel.tsx` | UI panel |

See [projects and sessions](features--projects-and-sessions) for project selection.
