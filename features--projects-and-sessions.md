# Projects and sessions

Active contributors: Zachary BENSALEM

## Purpose

A Fleet project is a registered local directory. A session is an upstream Prime
Agent conversation assigned to a project. `ProjectRegistry` persists the
association while Prime Agent persists the transcript and runtime state.

## Project registry

`web/server/src/project-registry.ts` stores version-1 JSON at
`~/.prime/agent/fleet-projects.json`. It keeps project IDs, display names,
canonical real paths, status, timestamps, and a session assignment map.
Unregistering is soft; a later registration of the same canonical path can
revive the record.

Directory selection uses `ProjectRegistry.browse`. It skips dot directories,
limits the result to 200 entries, and returns ten-minute opaque directory
tokens. `web/server/src/handlers/projects.ts` accepts a token or absolute
path, never a browser-derived project filesystem path.

## Session lifecycle

| Operation | Implementation |
| --- | --- |
| Create | `web/server/src/handlers/chat-new.ts` and `PrimeBridge.createSession` |
| List | `web/server/src/handlers/chat-sessions.ts` and `web/server/src/handlers/projects.ts` |
| Resume | `web/server/src/handlers/chat-resume.ts` and `PrimeBridge.resumeSessionById` |
| Rename | `web/server/src/handlers/chat-session-mutations.ts` |
| Delete | `PrimeBridge.deleteSession` |
| Fork in place | `PrimeBridge.forkSession` |
| Fork into project | `PrimeBridge.forkSessionIntoProject` and `web/server/src/handlers/projects.ts` |

The bridge reuses a live connection, otherwise it lists the configured daemon
store and reopens a transcript after containment checks. Delete aborts the
worker, removes the transcript and Fleet sidecars, and unassigns the session.
Forks use server-side `SessionManager`, copy supported presentation state, and
carry model, thinking level, service tier, and OpenUI mode.

![Fleet workspace showing the chat surface and right-side panels](../images/web-app-workspace.png)

```mermaid
graph TD
    Sidebar["Session sidebar"] --> App["useChatWorkspaceData"]
    App --> API["chatClient"]
    API --> Handlers["projects / session handlers"]
    Handlers --> Registry["ProjectRegistry"]
    Handlers --> Bridge["PrimeBridge"]
    Bridge --> Daemon["Prime daemon session store"]
```

## Browser state

`web/app/src/lib/pi/use-chat-workspace-data.ts` selects the active project and
most recently updated session, coordinates queries and actions, and clears
pending attachments when the workspace changes. `web/app/src/lib/pi/use-chat-storage.ts`
persists active session/project metadata. The design sidebar under
`web/design/src/components/product/fleet-pi/session-sidebar/` handles project
and session menus, search, directory browsing, and dialogs.

## Entry points for modification

Change project persistence or token rules in
`web/server/src/project-registry.ts`; change session ownership and fork/delete
cleanup in `web/server/src/prime-bridge.ts`. Keep project IDs opaque and add
server tests for path containment, unresumable sessions, and sidecar cleanup.

## Key source files

| File | Purpose |
| --- | --- |
| `web/server/src/project-registry.ts` | Project records and assignments |
| `web/server/src/handlers/projects.ts` | Project endpoints and status |
| `web/server/src/prime-bridge.ts` | Session lifecycle and forks |
| `web/server/src/daemon-runtime.ts` | Session directory and catalog calls |
| `web/server/src/session-list.ts` | Normalizes daemon list rows |
| `web/app/src/lib/pi/use-chat-workspace-data.ts` | Client orchestration |
| `web/app/src/lib/pi/use-chat-storage.ts` | Active metadata persistence |
| `web/design/src/components/product/fleet-pi/session-sidebar/` | Sidebar UI |

See [the workspace browser](features--workspace-browsing) for contained file access.
