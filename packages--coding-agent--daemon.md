# coding-agent daemon

Active contributors: kt, Sebastian Müller, Seth Karten

## Purpose

The headless daemon: a long-lived background process that owns live
`AgentSessionRuntime` instances and exposes a small JSONL protocol over a local
Unix socket. CLI clients and the agents view attach/detach from sessions without
disposing the agent loop, so work survives client exit.

## Directory layout

```
packages/coding-agent/src/modes/daemon/
├── daemon-mode.ts               # server side: socket server, command dispatch (~7.3k lines)
├── daemon-supervisor.ts         # supervisor process owning worker children + ownership files
├── daemon-supervisor-ownership.ts
├── daemon-worker-client.ts      # in-daemon proxy to a session worker process
├── daemon-worker-protocol.ts    # supervisor<->worker framing
├── daemon-protocol.ts           # wire types, protocol version/schema revision, env collectors
├── daemon-socket.ts / ../utils/daemon-socket-path.ts   # socket path resolution + liveness
├── daemon-client.ts             # client-side connection used by DaemonAgentConnection
├── daemon-client-env.ts / daemon-errors.ts
├── daemon-session-list.ts / saved-session-catalog.ts / saved-session-info.ts
├── active-session-state.ts      # per-session live state (queue, cwd, admission)
├── heartbeat-catalog.ts         # aggregated heartbeat roster for clients
├── daemon-catalog-process.ts    # detached catalog listing subprocess
├── daemon-session-summarizer.ts / snapshot-transcript-cache.ts
├── compact-session-stream.ts    # streamed compaction progress to attached clients
├── command-recovery-journal.ts / worker-recovery-journal.ts  # crash recovery journals
├── mutation-drain-latch.ts      # ordered mutation draining during handoff
├── rlm-ledger.ts / rlm-subagent-display.ts
└── daemon-extension-binding.ts / daemon-runtime-identity.ts / daemon-session-id.ts
```

## Key abstractions

| Abstraction | File | Role |
|---|---|---|
| `DAEMON_PROTOCOL_NAME/VERSION`, `DAEMON_SCHEMA_REVISION` | `packages/coding-agent/src/modes/daemon/daemon-protocol.ts` | `prime-agent.daemon`, version 7, schema revision 22; capability negotiation |
| `DaemonClientCapability` / server capabilities | `packages/coding-agent/src/modes/daemon/daemon-protocol.ts` | `attach_snapshot`, `event_sequence`, `extension_ui`, `slim_attach`, `heartbeat_catalog`, `transient_bash`, ... |
| `DaemonModeOptions` / `runDaemonMode` | `packages/coding-agent/src/modes/daemon/daemon-mode.ts` | Server lifecycle: socket bind, client registry, event cursors with generation+sequence replay |
| Supervisor | `packages/coding-agent/src/modes/daemon/daemon-supervisor.ts` | Owns worker child processes (`owned-session-worker`), restart/recovery, rotating logs via `packages/coding-agent/src/config.ts` |
| `DaemonWorkerClient` | `packages/coding-agent/src/modes/daemon/daemon-worker-client.ts` | Per-session worker handle the daemon proxies commands/events through |
| `DaemonClient` | `packages/coding-agent/src/modes/daemon/daemon-client.ts` | Client transport: attach, prompt, events, capability checks |
| Session lease | `packages/coding-agent/src/core/session-lease.ts` | Prevents two runtimes on one transcript file (`acquireSessionLease`, startId verification) |
| Journals | `command-recovery-journal.ts`, `worker-recovery-journal.ts` | Reconstruct in-flight state after daemon or worker crashes |

## How it works

1. **Launch**: interactive mode or `pi daemon` starts the supervisor
   (`packages/coding-agent/src/cli/daemon-launch.ts`), which binds the resolved socket
   path and writes ownership/pid files. Workers are spawned per session with
   `DAEMON_WORKER_ACTIVE_SESSION_ID_ENV` set.
2. **Attach**: a client connects and sends an envelope negotiated against
   `DAEMON_PROTOCOL_VERSION`; the daemon replies with a snapshot
   (transcript entries, queue state, model catalog) plus a replay cursor
   `{ generation, sequence }`. Missed events are re-sent by sequence.
3. **Commands**: prompts, aborts, compaction, model cycling, tree navigation, side
   questions, transient bash, and extension UI requests arrive as typed commands;
   `active-session-state.ts` enforces queue lanes and prompt admission
   (`packages/coding-agent/src/core/prompt-admission.ts`).
4. **Events**: session events are enveloped with monotonically increasing sequences;
   extension dialogs are forwarded to whichever client owns the connection, exactly
   like the fleet's pending-dialog flow.
5. **Sessions without workers**: saved-session catalogs and the summarizer serve
   listings from JSONL transcripts on disk; deletion goes through
   `packages/coding-agent/src/core/session-file-actions.ts`.
6. **Recovery**: journals plus the orphan-process journal
   (`packages/coding-agent/src/core/orphan-process-journal.ts`) let a restarted
   supervisor reap stale kernels and resume or passivate idle sessions
   (`DEFAULT_IDLE_EVICTION_MINUTES`).

```mermaid
graph TD
    CLI["CLI / agents view"] --> DC["DaemonClient"]
    DC -->|"JSONL over unix socket"| DM["daemon-mode server"]
    DM --> Cap["capability negotiation + event cursors"]
    DM --> Sup["daemon-supervisor"]
    Sup -->|"worker-protocol"| W1["session worker A"]
    Sup --> W2["session worker B"]
    W1 --> ASR1["AgentSessionRuntime"]
    W2 --> ASR2["AgentSessionRuntime"]
    ASR1 --> Lease["session-lease on transcript"]
    ASR1 --> Ev["AgentConnectionSessionEvent stream"]
    Ev --> DC
```

## Integration points

- `DaemonAgentConnection` (`packages/coding-agent/src/modes/agent-connection/daemon-agent-connection.ts`)
  wraps `DaemonClient` behind the mode-agnostic `AgentConnection` seam also implemented
  in-process — that seam is what lets TUI and fleet share semantics.
- Fleet runs its own HTTP path instead of attaching to this daemon:
  `web/server/src/prime-bridge.ts` builds sessions directly. The daemon matters for the
  terminal product and for understanding upstream session semantics; wire reference at
  [api/daemon-protocol](api--daemon-protocol), architecture context at
  [overview/architecture](overview--architecture).
- Protocol constants surface in the public SDK exports; when an upstream sync raises
  them, review `web/docs/architecture/fleet-adapter-contract-v1.md` per `AGENTS.md`.

## Entry points for modification

Vendored — upstream only. Daemon behavior is upstream-owned
(`packages/coding-agent/src/modes/daemon/`); fleet must not fork it. Client-side env
plumbing consumed by fleet lives in `web/server`.

## Key source files

| File | Contents |
|---|---|
| `packages/coding-agent/src/modes/daemon/daemon-mode.ts` | Server core (~7.3k lines) |
| `packages/coding-agent/src/modes/daemon/daemon-protocol.ts` | Wire contract + revisions |
| `packages/coding-agent/src/modes/daemon/daemon-supervisor.ts` | Process supervision |
| `packages/coding-agent/src/modes/daemon/daemon-client.ts` | Client transport |
| `packages/coding-agent/src/core/session-lease.ts` | Cross-process transcript locking |
