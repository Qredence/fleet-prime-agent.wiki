# coding-agent rlm-runtime

Active contributors: Mario Zechner, kt, Seth Karten

## Purpose

Recursive subagents (RLM: recursive language model runtime) and the `/refine`
self-improvement loop. Python code inside the kernel calls `await rlm('task')`
to spawn child agent sessions; the host resolves those requests, tracks depth,
and routes results back. Refinement closes the loop by letting an agent propose
edits to its own prompt/memory/skill/subagent configuration.

## Directory layout

```
packages/coding-agent/src/core/
├── rlm-runtime.ts        # request types, name/thinking/model normalization, SubagentRuntimeHost
├── rlm-max-depth.ts      # depth limits and defaults
├── autonomous.ts         # autonomous continuation policy + quality gates
├── agent-messages.ts     # agent-to-agent messaging (parent/sibling/child delivery)
├── agent-observe.ts      # observe/roster host handlers for orchestration
├── cron-jobs.ts          # heartbeat + cron scheduling feeding autonomous runs
├── prompts/rlm.ts        # RLM system-prompt sections (delegation, kernel discipline)
└── refinement/
    ├── refinement.ts     # HarnessState persistence + proposal application
    └── index.ts
prime-agent-runtime/src/rlm/__init__.py  # kernel-side rlm facade issuing host requests
```

## Key abstractions

| Abstraction | File | Role |
|---|---|---|
| `RlmRunRequest` / `RlmRunHandler` | `packages/coding-agent/src/core/rlm-runtime.ts` | A `rlm.run` host request carrying prompt, kwargs, spawning cell source |
| `SubagentRuntimeHost` | `packages/coding-agent/src/core/rlm-runtime.ts` | Host API the session uses to spawn child runtimes (`createRlmSubagentRuntime`) |
| `RlmSpawnHandle`, registry entries | `packages/coding-agent/src/core/rlm-runtime.ts` | Child identity: `rlm_child_id`, session dir/name, model; registry statuses running/completed/error |
| Depth controls | `packages/coding-agent/src/core/rlm-max-depth.ts` | `rlmDepth` / `rlmMaxDepth` plumbed through `AgentSessionCreationOptions` |
| `AgentAutonomousConfig` | `packages/coding-agent/src/core/autonomous.ts` | Continuation policy: usage accounting, quality gates, enable/disable state |
| Heartbeat/cron | `packages/coding-agent/src/core/cron-jobs.ts` | Scheduled prompts that wake idle agents; delivery modes normalized here |
| `HarnessState` | `packages/coding-agent/src/core/refinement/refinement.ts` | Persisted entries per kind (prompt, memory, skill, subagent) + refinement event log (`refinements.jsonl`) |
| `RefinementProposal` / `RefinementEdit` | `packages/coding-agent/src/core/refinement/refinement.ts` | Proposed create/update/delete operations applied to harness entries |

## How it works

1. **Kernel bootstrap** injects the `rlm` facade into the kernel (see
   [coding-agent kernel](packages--coding-agent--kernel)). The shim opens a comm on target `host.request`
   and sends typed payloads such as `{ type: "rlm.run", prompt, ... }`.
2. **Host dispatch**: `KernelManager` routes the payload to the handler registered in
   `packages/coding-agent/src/core/sdk.ts` / daemon wiring, tagging it with the
   triggering cell's source so UIs can attribute spawns.
3. **Child spawn**: the handler validates name/thinking/model via normalizers in
   `packages/coding-agent/src/core/rlm-runtime.ts`, enforces depth from
   `packages/coding-agent/src/core/rlm-max-depth.ts`, then asks the
   `SubagentRuntimeHost` (daemon supervisor or in-process factory) to build a child
   `AgentSessionRuntime` with `rlmDepth+1`. Admission returns a handle immediately;
   results reach parents only through agent messages or files.
4. **Messaging**: children talk back over `packages/coding-agent/src/core/agent-messages.ts`
   (rate-limited, queue-capped), surfacing as `KernelSentAgentMessage` display payloads
   and daemon roster events. `rlm-heartbeat` skill plus cron jobs keep long-running
   children observable; `autonomous.ts` gates continued work.
5. **Refinement**: the bundled `refine` skill triggers analysis of a serialized branch
   (`serializeConversation`); the model proposes edits, validated and applied against
   `HarnessState`, recorded in `refinements.jsonl`. Sessions can gate this with
   `serializedRefine` and `SessionBeforeRefineEvent` interception.

```mermaid
graph TD
    Cell["kernel cell await rlm task"] --> Shim["rlm shim prime-agent-runtime"]
    Shim -->|"host.request rlm.run"| KM["KernelManager dispatch"]
    KM --> RR["RlmRunHandler normalize + depth check"]
    RR --> Host["SubagentRuntimeHost"]
    Host --> Child["child AgentSessionRuntime depth N+1"]
    Child -->|"agent-message"| AM["agent-messages router"]
    AM --> Parent["parent session events"]
    Cron["cron-jobs heartbeat"] --> Child
    Child -->|"refine skill"| Ref["refinement apply -> HarnessState"]
```

## Integration points

- Daemon-side spawn hosting and ledgers:
  `packages/coding-agent/src/modes/daemon/rlm-ledger.ts`,
  `packages/coding-agent/src/modes/daemon/rlm-subagent-display.ts`; see
  [coding-agent daemon](packages--coding-agent--daemon).
- Fleet presentation of RLM children flows through
  `web/server/src/event-mapper.ts` into `PrimeAgentRlmChild` frames
  ([features/streaming-chat](features--streaming-chat)).
- Kernel mechanics and snapshotting: [coding-agent kernel](packages--coding-agent--kernel).

## Entry points for modification

Vendored — upstream only. Spawn policy lives upstream in
`packages/coding-agent/src/core/rlm-runtime.ts` and
`packages/coding-agent/src/core/autonomous.ts`; refinement logic in
`packages/coding-agent/src/core/refinement/`.

## Key source files

| File | Contents |
|---|---|
| `packages/coding-agent/src/core/rlm-runtime.ts` | Request/handle types and normalizers (~260 lines) |
| `packages/coding-agent/src/core/rlm-max-depth.ts` | Depth ceiling constants |
| `packages/coding-agent/src/core/autonomous.ts` | Autonomous continuation + quality gates |
| `packages/coding-agent/src/core/prompts/rlm.ts` | Delegation/kernel-discipline prompt sections |
| `packages/coding-agent/src/core/refinement/refinement.ts` | Harness state machine (~1k lines) |
| `prime-agent-runtime/src/rlm/__init__.py` | Kernel-side facade (`run`, `find_models`, `list_subagents`) |
