# Managed IPython kernels

## Active contributors

- Zachary BENSALEM

## User story

You ask the agent to analyze data in a notebook style. Behind the scenes Fleet has already warmed an IPython kernel environment for the project, so the first `ipython` tool call runs without a cold-start wait; each cell streams back as a compact `In [n]` card, and plan documents the agent produces are stored as durable sidecars that survive reloads, branches, and forks.

## How it works

### Provisioning and readiness

The kernel is owned by the engine: `IpythonKernelProvisioner` is imported from `prime-agent`, and Fleet's job is to make sure it is ready and to surface that state. `PrimeBridge.ensureKernelReady(cwd)` (`web/server/src/prime-bridge.ts`) keeps one promise per resolved cwd, racing `provisioner.ensure()` against a 30-second timeout (the bridge's `kernelTimeoutMs`, set by the singleton in `web/server/src/singleton.ts`). `kernelReadyState` reports the lifecycle: `not-started` → `pending` → `{ ok: true }` or a failure reason. Provisioning requires Python 3.10 or later, documented in `README.md` and `packages/fleet-prime/README.md`.

Kernels spawn per **project cwd, not per session**: `POST /api/chat/new` kicks `ensureKernelReady(project.canonicalPath)` fire-and-forget (session creation in the bridge does the same), because a cold virtualenv boot takes about 30 seconds and the user should not wait behind it. Readiness is lazily awaited by the `ipython` tool itself on first use, so chat is never blocked and failures surface exactly when the tool is invoked rather than as a session-creation error.

### Health surface

`GET /api/health` (`web/server/src/handlers/health.ts`) returns `{ ok, kernel, uptimeMs }` where `kernel` is the bridge's readiness snapshot. On the client, `useKernelHealth` (`web/app/src/lib/pi/use-kernel-health.ts`) polls every 15 seconds and feeds the workspace header indicator (`use-chat-workspace-header.tsx`), so a broken Python setup is visible before the first cell fails.

```mermaid
sequenceDiagram
    participant U as Browser
    participant H as handleChatNewPost
    participant B as PrimeBridge
    participant K as IpythonKernelProvisioner
    participant E as Engine (daemon)
    U->>H: POST /api/chat/new
    H->>B: ensureKernelReady(project cwd) — fire-and-forget
    B->>K: ensure() raced against 30 s timeout
    H->>B: createSession(...)
    Note over K: venv boot overlaps the first turn
    U->>E: prompt that triggers an ipython tool call
    E->>B: lazy readiness await on first use
    E-->>B: tool events (code, stdout, stderr, result, errors)
    B-->>U: IpythonTool cell card + artifact run
    U->>H: GET /api/health (every 15 s) shows kernel state
```

### Execution results as tool output

Cells execute inside the engine; Fleet renders what comes back. The [event mapper](packages--web-server--event-mapper) classifies `ipython`/`jupyter` calls as kernel tools, and the card renderer (`IpythonTool` in `web/design/src/components/registry/beui/agents/tools/ipython-tool.tsx`) shows an `In [n]` label — a per-tool-call counter — with `Running cell`, `Ran cell`, or `Cell failed` states, a `kernel restarted` marker when `kernelRestarted` is set, and output drawn from the result, stdout, stderr, or error value; `%%bash` cells are labeled `shell`. In the Artifacts panel, `kind: "ipython"` artifacts render the code with Python syntax (switching to bash when the cell starts with `%%bash`) plus stdout/stderr/result sections, alongside the bash and diff artifacts produced by other tools.

### Managed plan presentations

Alongside the kernel, Fleet manages a per-session plan sidecar: `web/server/src/managed-plan-presentations.ts` stores validated `ChatPlanPresentation` records at `session-plan-presentations/<sessionId>/presentations.json` next to the transcript. `PUT /api/chat/session` (`web/server/src/handlers/chat-plan-presentation.ts`) associates a record with the hydrated assistant-message id (`${sessionId}-mN`), falling back to a stored `clientMessageId` for run-scoped streamed ids and, on first write only, to the last assistant message (409 when neither matches). The sidecar is deliberately invalidated when positional ids shift — on transcript compaction and on `/tree` branch navigation — rather than risk rendering records against the wrong messages. Forks copy their records with ids rewritten to the forked session and entries beyond the forked message count dropped (`copyManagedPlanPresentationsForFork`), and `GET /api/chat/session` and `POST /api/chat/resume` return the sidecar alongside messages so plans reload with the conversation.

### Kernel lifetime and shutdown

Fleet never starts or stops the kernel process itself — that belongs to the upstream provisioner. Deleting a session (`deleteSession`) tears down the daemon worker, transcript, attachment and plan sidecars, and unassigns the project, but kernel provisioning stays cached for the project cwd so the next session reuses the warm environment. The readiness caches are only cleared explicitly in tests (`resetForTests`).

## Key modules

| Module | What it does |
| --- | --- |
| `web/server/src/prime-bridge.ts` | `ensureKernelReady` / `kernelReadyState`: per-cwd provisioning gate and readiness snapshot |
| `web/server/src/singleton.ts` | Bridge defaults: `kernelTimeoutMs: 30_000`, ring buffer, dialog timeouts |
| `web/server/src/handlers/chat-new.ts` | Project resolution and the fire-and-forget kernel prewarm on session creation |
| `web/server/src/handlers/health.ts` | `GET /api/health` with the kernel readiness field |
| `web/app/src/lib/pi/use-kernel-health.ts` | 15-second health polling for the header indicator |
| `web/design/src/components/registry/beui/agents/tools/ipython-tool.tsx` | `In [n]` cell cards: states, restart marker, output rendering |
| `web/design/src/components/registry/beui/agents/tools/tool-renderer.tsx` | Routes `ipython` tool parts to the card |
| `web/server/src/managed-plan-presentations.ts` | Plan sidecar load/upsert/delete/fork-copy under `session-plan-presentations/` |
| `web/server/src/handlers/chat-plan-presentation.ts` | `PUT /api/chat/session`: message association for plan records |
| `web/server/src/handlers/chat-session.ts` | Returns plan presentations and the artifact presentation on eager-load |

## Configuration and extension points

- `kernelTimeoutMs` is a `PrimeBridge` option (30 s default) bounding the provisioning wait.
- The health poll interval is a parameter of `useKernelHealth` (default 15 s).
- Plan sidecar location is derived from the transcript path (sibling `session-plan-presentations/`), so it follows the configured session store automatically.
- Python 3.10+ is the only environment requirement; the provisioner owns venv creation per cwd.

## Integration with the rest of the system

Kernel readiness and plan sidecars hang off the session model described in [projects and sessions](features--projects-and-sessions): sessions bind to a project cwd, the sidecars live next to the transcript, and delete/fork flows clean up or copy them. Cell output flows through the same streaming pipeline as every other tool ([streaming chat](features--streaming-chat), [tool cards](features--tool-cards), [event mapper](packages--web-server--event-mapper)) and lands in the artifacts panel ([session presentation](features--session-presentation), [openui artifacts](features--openui-artifacts)). The health endpoint is part of [the web API](api--web-api).
