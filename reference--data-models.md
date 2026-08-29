# Data models

Active contributors: Zachary BENSALEM

The persistent data structures Fleet owns, where they live, and who reads and writes them. Engine internals (JSONL transcript format, auth and settings schemas) are upstream-owned; Fleet interacts with them through the pinned runtime. Wire request/response shapes are zod-validated in `web/protocol/src/schemas/chat.ts` and documented in [Web API](api--web-api).

## fleet-projects.json

Fleet's project registry, persisted by `web/server/src/project-registry.ts` at `~/.prime/agent/fleet-projects.json`. Atomic writes via temp file + rename; a missing or corrupt file is recoverable (the launch directory is recreated as the initial project).

```json
{
  "version": 1,
  "projects": [
    {
      "projectId": "5f3a1b2c-…",
      "name": "my-project",
      "canonicalPath": "/Users/me/code/my-project",
      "createdAt": "2026-08-20T09:12:44.123Z",
      "updatedAt": "2026-08-28T14:02:00.456Z",
      "status": "active"
    }
  ],
  "sessionAssignments": {
    "0195c1e2-…": "5f3a1b2c-…"
  }
}
```

| Field | Type | Notes |
| --- | --- | --- |
| `version` | `1` | Only version 1 exists; unknown/corrupt payloads fall back to a fresh registry |
| `projects[].projectId` | `ProjectId` (opaque string, zod `^[A-Za-z0-9][A-Za-z0-9._:-]*$`, max 160) | Server-owned UUID; the browser must never infer a path from it |
| `projects[].name` | string (1-256) | Defaults to the directory basename; editable via rename |
| `projects[].canonicalPath` | absolute path, `realpath`-normalized | Symlinks are resolved, so one directory cannot be registered twice |
| `projects[].createdAt` / `updatedAt` | ISO timestamps | `updatedAt` drives the sidebar sort order |
| `projects[].status` | `"active" \| "unregistered"` | Unregistering is soft: records stay on disk and re-registering the same path revives them |
| `sessionAssignments` | `Record<sessionId, ProjectId>` | Session-to-project binding. Populated on first `projectIdForSession` hit (by cwd lookup) and on explicit assignment; stale references to unregistered projects are ignored |

In-memory extras not persisted: directory browse tokens (random UUIDs with a 10-minute TTL mapping to canonical paths, capped at 200 entries per listing) power the "Open project folder" picker.

## presentation.json

Fleet-owned session presentation sidecar, persisted by `web/server/src/prime-agent-presentation.ts` next to the transcript at `~/.prime/agent/session-artifacts/<sessionId>/presentation.json` (`<sessionId>` is the transcript filename without `.jsonl`). Written atomically (temp file + rename) and always round-tripped through `PrimeAgentSessionPresentationSchema` from `web/protocol/src/chat-protocol.zod.ts`, so a corrupted file silently loads as "no presentation".

The full type lives in [Session presentation](primitives--session-presentation). In short:

```ts
type PrimeAgentSessionPresentation = {
  revision: number;
  sessionName?: string;
  thinkingLevel?: ChatThinkingLevel;
  serviceTier?: ChatServiceTier;
  goal?: PrimeAgentGoal;
  recap?: string;
  parent?: PrimeAgentParentSession;
  rlmTree?: PrimeAgentRlmTree;
  userBash: Array<PrimeAgentUserBash>;
  rlmChildren: Array<PrimeAgentRlmChild>;
  refinements: Array<PrimeAgentRefinement>;
  artifactRuns: Array<PrimeAgentArtifactRun>;
};
```

Presentation ids for browser records (e.g. artifact run ids) are derived with `stablePresentationId`, a FNV-1a hash suffix that keeps ids stable and secret-free.

## Managed attachments

Uploaded attachments, owned by `web/server/src/managed-attachments.ts`. Limits are defined once in `web/protocol/src/fleet-contract.ts`: `MAX_ATTACHMENT_BYTES = 25 MiB` per file, `MAX_TURN_ATTACHMENT_BYTES = 100 MiB` per turn, at most 16 attachments per turn (enforced in `ChatRequestSchema`).

Storage layout, sibling to the session store:

```
~/.prime/agent/session-attachments/<sessionId>/
  <attachmentId><ext>      # raw bytes, e.g. 3f2a….pdf
  <attachmentId>.json      # metadata: { ...UploadedAttachment, dataFile }
```

| Aspect | Detail |
| --- | --- |
| `attachmentId` | `crypto.randomUUID()`, validated as `z.uuid()` in `UploadedAttachmentSchema` |
| File names | Display name sanitized (control chars stripped, 512-char cap); extension kept only when it matches `.[a-z0-9]{1,12}` |
| Containment | Both data and metadata paths must stay inside the session root (`contained` check) |
| Metadata (`UploadedAttachment`) | `{ kind: "upload", attachmentId, name, mimeType, size }`; the on-disk JSON additionally records `dataFile` |
| Validation at turn time | `validateManagedAttachments` rejects duplicates, unknown ids, and size mismatches between disk and metadata (400), and enforces the 25 MiB / 100 MiB caps (413) |
| MIME types | Must match `^[\w.+-]+\/[\w.+-]+$` |
| Lifecycle | Session-scoped: `deleteManagedAttachments` clears the whole session folder; `deleteManagedAttachmentsForSession` removes it when the session itself is deleted |

The second attachment kind on the wire is `{ kind: "workspace", relativePath, ... }` (`WorkspaceAttachmentSchema`), which references a file inside the project rather than managed storage.

## Plan presentations

Durable plan-mode records owned by `web/server/src/managed-plan-presentations.ts`, stored at `~/.prime/agent/session-plan-presentations/<sessionId>/presentations.json` as a JSON array:

```json
[
  {
    "assistantMessageId": "0195c1e2-…-m4",
    "clientMessageId": "msg_…",
    "state": {
      "mode": "plan",
      "executing": false,
      "pendingDecision": true,
      "completed": 2,
      "total": 5,
      "todos": [{ "step": 1, "text": "…", "completed": false }],
      "message": "Awaiting approval"
    }
  }
]
```

`ChatPlanPresentation` and `ChatPlanState` are defined in `web/protocol/src/chat-protocol.ts` and validated by `ChatPlanPresentationSchema`. Records are keyed by `assistantMessageId` (pattern `<sessionId>-m<index>`); `copyManagedPlanPresentationsForFork` rewrites those ids for forked sessions and drops records whose message index was cut by the fork.

## Session store resolution

`sessionDirectoryForCwd` in `web/server/src/daemon-runtime.ts` decides where transcripts live, in order:

1. `PRIME_AGENT_SESSION_DIR` environment variable
2. `PRIME_AGENT_CODING_AGENT_SESSION_DIR` (legacy alias)
3. `sessionDir` from the engine settings (`SettingsManager.getSessionDir()`, cwd-scoped; `~` and `~/` are expanded)
4. Default: `~/.prime/agent/sessions/`

Relative values resolve against the session cwd. Returning an explicit default (instead of whatever a daemon was once started with) keeps a daemon started with a one-off `--session-dir` from hiding sessions from Fleet. Session listing goes through the daemon `list` request against this directory (`listDaemonSessions`), with a fallback session path computed as `<sessionDir>/<sessionId>.jsonl` when a connection reports no file yet.

## Engine JSONL transcripts

Transcripts at `~/.prime/agent/sessions/<sessionId>.jsonl` are owned by the upstream engine (format, versioning, migrations V1→V3). Fleet never parses the JSONL itself. It reads session metadata through the engine's `SessionManager` (open, history, rename, fork, import/export) and lists sessions through the daemon protocol; `web/server/src/session-list.ts` normalizes the rows across `SessionInfo`/`SessionSummary` shapes and Vite HMR boundaries. The engine also keeps a per-session artifact directory (`session-artifacts/<sessionId>/`) that Fleet uses for its `presentation.json` sidecar without touching engine files.

## Wire schemas

All request/response bodies in `web/protocol/src/schemas/` (`chat.ts`, `catalog.ts`, `settings.ts`, `shared.ts`, `misc.ts`) are zod 4 schemas with OpenAPI metadata (via `@asteasolutions/zod-to-openapi`), matching the TypeScript types in `web/protocol/src/chat-protocol.ts`. Core identifiers:

| Schema | Constraint |
| --- | --- |
| `SessionIdSchema` | 1-160 chars, `^[A-Za-z0-9][A-Za-z0-9._:-]*$` |
| `ProjectIdSchema` | same shape as `SessionIdSchema`; opaque to the browser |
| `WorkspaceRelativePathSchema` | max 4096, backslashes normalized, rejects absolute paths, NUL bytes, and `..` segments |
| `ChatRequestSchema` | turn body; attachments capped at 16 entries and 100 MiB of uploads via `superRefine` |

See [Web API](api--web-api) for the endpoint-level reference.

## Related

- [Configuration](reference--configuration): env vars and file locations referenced here
- [Session presentation](primitives--session-presentation): how `presentation.json` content is built and rendered
- [Web server](packages--web-server): the adapter layer that owns all of the above
- [Web API](api--web-api): HTTP endpoints that produce and consume these models
