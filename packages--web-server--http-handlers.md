# HTTP handlers

Active contributors: Zachary BENSALEM

## Purpose

The modules under `web/server/src/handlers/` implement Fleet's request
surface as small `Request => Promise<Response>` functions. They parse shared
Zod schemas, resolve a project or session through `PrimeBridge`, and return
browser-safe JSON or stream responses. `web/app/src/routes/api/` supplies the
TanStack Start route registration.

## Handler groups

| Group | Main source files | Responsibilities |
| --- | --- | --- |
| Chat turns and streams | `web/server/src/handlers/chat.ts`, `web/server/src/handlers/chat-events.ts`, `web/server/src/handlers/chat-abort.ts`, `web/server/src/handlers/chat-queue.ts` | Active NDJSON turns, SSE, cancellation, queue mutation |
| Sessions | `web/server/src/handlers/chat-new.ts`, `web/server/src/handlers/chat-resume.ts`, `web/server/src/handlers/chat-session.ts`, `web/server/src/handlers/chat-sessions.ts`, `web/server/src/handlers/chat-session-mutations.ts` | Create, hydrate, resume, list, rename, delete |
| Dialogs and commands | `web/server/src/handlers/chat-question.ts`, `web/server/src/handlers/chat-command.ts`, `web/server/src/handlers/chat-commands.ts` | Answer extension UI, execute session commands, list command catalog |
| Models and providers | `web/server/src/handlers/chat-model.ts`, `web/server/src/handlers/chat-models.ts`, `web/server/src/handlers/chat-models-discover.ts`, `web/server/src/handlers/chat-providers.ts`, `web/server/src/handlers/chat-providers-oauth.ts` | Selection, catalog, discovery, credentials, OAuth |
| Settings and resources | `web/server/src/handlers/chat-settings.ts`, `web/server/src/handlers/chat-resources.ts` | Effective Pi settings and project resources |
| Artifacts and attachments | `web/server/src/handlers/chat-openui-artifact.ts`, `web/server/src/handlers/chat-attachments.ts`, `web/server/src/handlers/chat-plan-presentation.ts` | Validated OpenUI, uploads, and plan sidecars |
| Projects | `web/server/src/handlers/projects.ts` | Project CRUD, directory browse, cross-project fork |
| Workspace | `web/server/src/handlers/workspace-tree.ts`, `web/server/src/handlers/workspace-file.ts`, `web/server/src/handlers/workspace-browse.ts` | Tree and contained file reads |
| Health | `web/server/src/handlers/health.ts` | Kernel readiness and process status |

## Common request path

```mermaid
graph LR
    Request["TanStack route Request"] --> Parse["Zod parse"]
    Parse --> Resolve["Project/session resolution"]
    Resolve --> Operation["PrimeBridge or registry operation"]
    Operation --> Response["JSON, NDJSON, or SSE Response"]
    Response --> Browser["web/app client"]
```

Handlers should run inside `wrapApiHandler` from
`web/server/src/wrap-api-handler.ts`. It converts errors into a
`FleetErrorEnvelope`, preserves valid HTTP status codes, maps daemon
disconnects to `NETWORK_DISCONNECTED`, and removes local filesystem paths from
messages.

## Stream endpoints

`handleChatPost` validates `ChatRequest`, resolves the live or persisted
session, validates managed attachments, writes a `start` frame, subscribes to
bridge events, and returns an NDJSON stream. It ends on a terminal `done` or
`error`, with a transcript fallback if a listener was lost during a hot
reload.

`handleChatEventsGet` supports both root session streams and authorized child
streams. It sends `connected`, an optional snapshot, replayed events, and a
15-second heartbeat. A cursor outside the bounded buffer yields a
`resync-required` state.

## Security-sensitive handlers

Project creation accepts either a canonical absolute directory or a short-lived
opaque token from `ProjectRegistry.browse`. Workspace file reads use
`resolveContainedWorkspacePath` and a size limit. Attachment reads validate
metadata, byte length, and containment before returning data. Child streams
are authorized from parent presentation and daemon lineage, not browser paths.
OpenUI artifact writes call the protocol validator before persistence.

## Entry points for modification

Add a new handler beside the closest existing group, parse a protocol schema,
wrap it with `wrapApiHandler`, export it from
`web/server/src/index.ts`, and mount it in a new
`web/app/src/routes/api/` file. Add focused tests in
`web/server/src/__tests__/` using deterministic bridge and connection seams.

## Key source files

| File | Purpose |
| --- | --- |
| `web/server/src/handlers/chat.ts` | Active chat request and NDJSON |
| `web/server/src/handlers/chat-events.ts` | Root and child SSE |
| `web/server/src/handlers/chat-session.ts` | Session hydration and plan writes |
| `web/server/src/handlers/projects.ts` | Project and fork endpoints |
| `web/server/src/handlers/chat-providers.ts` | Provider credentials and registrations |
| `web/server/src/handlers/chat-openui-artifact.ts` | Validated OpenUI persistence |
| `web/server/src/wrap-api-handler.ts` | Error envelope and safe messages |
| `web/app/src/routes/api/` | TanStack Start route wrappers |

See [Web API](api--web-api) for the public endpoint table.
