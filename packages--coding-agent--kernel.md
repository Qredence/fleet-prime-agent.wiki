# coding-agent kernel

Active contributors: kt, Kevin Thomas, Seth Karten

## Purpose

The managed IPython/Jupyter kernel subsystem. It boots, supervises, interrupts,
snapshots, and disposes the Python kernel that backs the default `ipython` tool
and the RLM runtime. The kernel-side half is the vendored Python shim in
`prime-agent-runtime/` (package `rlm`), installed into a dedicated kernel venv.

## Directory layout

```
packages/coding-agent/src/core/kernel/
├── index.ts               # KernelManager: ZMQ channels, execute queue, host requests, snapshots
├── bootstrap.ts           # ensureKernelPython(): provisions ~/.prime/agent/kernel-venv
├── bootstrap-cli.ts       # CLI helper to pre-provision (used by test:ci)
├── boot-gate.ts           # withKernelBootPermit(): global concurrency semaphore for boots
├── fork-server.ts         # Node client for the Linux forkserver (fast kernel forks)
├── fork-server-script.ts  # embedded Python forkserver protocol
└── state-snapshot.ts      # dill namespace snapshot/restore code + manifest parsing
prime-agent-runtime/
├── pyproject.toml / uv.lock
└── src/rlm/
    ├── __init__.py        # rlm facade: run(), find_models(), list_subagents(), Comm wiring
    ├── harness.py         # HarnessState CRUD (memories, skills, prompt notes, refinements)
    ├── mcp.py / mcp_base.py  # kernel-side MCP install + shutdown hook
    └── skill.py           # python skill contract helpers
```

## Key abstractions

| Abstraction | File | Role |
|---|---|---|
| `KernelManager` | `packages/coding-agent/src/core/kernel/index.ts` | Owns one kernel process; serializes cells; parses IOPub |
| `ensureKernelPython` | `packages/coding-agent/src/core/kernel/bootstrap.ts` | Builds/reuses the kernel venv with `ipykernel` + `prime-agent-runtime` |
| `withKernelBootPermit` | `packages/coding-agent/src/core/kernel/boot-gate.ts` | Caps concurrent boots (default ~2x cores; up to 128 with forkserver) via `PRIME_AGENT_MAX_CONCURRENT_KERNEL_BOOTS` |
| Forkserver | `packages/coding-agent/src/core/kernel/fork-server.ts` | Linux-only fork-without-exec fast path; always degrades to direct spawn on any failure |
| `HostRequestHandler(s)` | `packages/coding-agent/src/core/kernel/index.ts` | Typed Python-to-host calls over the `host.request` comm target (`rlm.run`, `goal.complete`, ...) |
| Snapshot config | `packages/coding-agent/src/core/kernel/state-snapshot.ts` | Debounced dill serialization of the user namespace (256 MiB total, 16 MiB per variable caps) |
| `rlm` shim | `prime-agent-runtime/src/rlm/__init__.py` | Kernel-side object exposing subagent spawn and harness state |

## How it works

1. **Boot**: `KernelManager.start()` asks `ensureKernelPython` for an interpreter
   (env override `PRIME_AGENT_KERNEL_PYTHON`, else the provisioned venv), acquires a
   boot permit, writes a loopback-only connection file (HMAC-SHA256 signed, mode 0600),
   and either forks from the forkserver or spawns
   `python -m ipykernel_launcher -f <connection>`.
2. **Wiring**: it connects ZeroMQ Dealer/Subscriber sockets to shell/iopub/control,
   waits for resolved ports (30s) and answers a `kernel_info_request` ready probe.
3. **Execution**: `execute()` queues cells (shell channel is request/reply). IOPub
   stream/result/display/error messages are folded into an `ExecuteResult`. Abort sends
   `interrupt_request` on control and force-resolves after a grace period.
4. **Bootstrap cell**: the first session cell injects the RLM bootstrap code from
   `packages/coding-agent/src/core/tools/ipython.ts`: `nest_asyncio`, `import rlm`,
   MCP shutdown hook, and callable wrappers for installed Python skills.
5. **Host requests**: the shim opens a comm on target `host.request`; the manager
   dispatches payloads to registered handlers (e.g. `rlm.run` spawning a child agent),
   tagging each request with the triggering cell's source code.
6. **State**: after each successful cell a debounced snapshot runs
   snapshot/list-names/restore generated cells so sessions resume with their namespace;
   oversized variables are pruned rather than silently dropped.
7. **Teardown**: graceful `shutdown_request`, then SIGTERM/SIGKILL fallbacks; orphan
   pids are journaled by `packages/coding-agent/src/core/orphan-process-journal.ts` so a
   later daemon start can reap leftovers.

```mermaid
graph TD
    Tool["ipython tool"] --> KM["KernelManager"]
    KM --> Gate["boot-gate semaphore"]
    KM --> Boot["bootstrap ensureKernelPython"]
    KM --> FS{"forkserver?"}
    FS -- "linux" --> Fork["fork pre-imported kernel"]
    FS -- "off/fail" --> Spawn["spawn ipykernel_launcher"]
    KM -->|"ZMQ shell/iopub/control"| Py["ipykernel process"]
    Py --> Shim["rlm shim prime-agent-runtime"]
    Shim -->|"host.request comm"| Host["HostRequestHandlers e.g. rlm.run"]
    KM --> Snap["state-snapshot dill files"]
```

## Integration points

- Consumed only through the `ipython` tool — see [coding-agent tools](packages--coding-agent--tools).
- RLM recursion uses host requests into `packages/coding-agent/src/core/rlm-runtime.ts`;
  see [coding-agent rlm-runtime](packages--coding-agent--rlm-runtime).
- Fleet readiness gating: `web/server/src/prime-bridge.ts` calls
  `IpythonKernelProvisioner.ensure()` before accepting a turn.
- The venv lives under the agent config dir (`~/.prime/agent/kernel-venv` by default);
  deleting it forces a rebuild on next boot.

## Entry points for modification

Vendored — upstream only. The Python shim ships verbatim inside the package build
(`copy-assets` copies `../../prime-agent-runtime` into `dist/`), so changes must land
upstream in both trees.

## Key source files

| File | Contents |
|---|---|
| `packages/coding-agent/src/core/kernel/index.ts` | KernelManager (~1.8k lines): lifecycle, execute, comms |
| `packages/coding-agent/src/core/kernel/bootstrap.ts` | Kernel venv provisioning |
| `packages/coding-agent/src/core/kernel/boot-gate.ts` | Boot concurrency limits |
| `packages/coding-agent/src/core/kernel/fork-server.ts` | Linux forkserver client |
| `packages/coding-agent/src/core/kernel/state-snapshot.ts` | Namespace snapshot/restore |
| `prime-agent-runtime/src/rlm/__init__.py` | Kernel-side rlm facade and comm handling |
| `prime-agent-runtime/src/rlm/harness.py` | Harness state persistence (memories/skills/refinements) |
