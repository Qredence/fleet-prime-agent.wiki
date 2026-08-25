# coding-agent tools

Active contributors: Mario Zechner, kt, Kevin Thomas

## Purpose

Tool implementations for `AgentSession`. The engine's default tool is `ipython`
(a persistent IPython kernel cell); `bash` and `edit` are the shell and
file-editing complements. All tools share truncation, rendering, and mutation
queue infrastructure and are exposed to extensions as overridable
`ToolDefinition`s.

## Directory layout

```
packages/coding-agent/src/core/tools/
├── index.ts                    # exports; createAllToolDefinitions() (ipython only by default)
├── ipython.ts                  # default tool: kernel cells, RLM bootstrap code, provisioner
├── bash.ts                     # shell command execution with spawn hooks
├── edit.ts / edit-diff.ts      # exact string replacement edits + diff computation
├── code-preview.ts             # command preview rendering before execution
├── truncate.ts                 # head/tail truncation with byte+line limits (DEFAULT_MAX_BYTES/LINES)
├── output-accumulator.ts       # streaming output buffer
├── file-mutation-queue.ts      # withFileMutationQueue(): serializes file mutations per path
├── tool-definition-wrapper.ts  # wrapToolDefinition(): adds render/details plumbing
├── render-utils.ts / path-utils.ts
└── ipython-cell-code.ts        # parses %%bash cells and bash escapes inside IPython
```

## Key abstractions

| Abstraction | File | Role |
|---|---|---|
| `createIpythonTool` / `IpythonKernelProvisioner` | `packages/coding-agent/src/core/tools/ipython.ts` | Executes Python in the managed kernel; provisions/boot-gates kernels |
| `createBashTool` / `BashOperations` | `packages/coding-agent/src/core/tools/bash.ts` | Shell exec with pluggable operations (remote/SSH overrides) |
| `createEditTool` / `EditOperations` | `packages/coding-agent/src/core/tools/edit.ts` | Unique-match string replacement with diff details |
| `withFileMutationQueue` | `packages/coding-agent/src/core/tools/file-mutation-queue.ts` | Per-path serialization so concurrent tools cannot interleave writes |
| `truncateHead/Tail/Line`, `TruncationResult` | `packages/coding-agent/src/core/tools/truncate.ts` | Output capping shared by all tools |
| `ToolDefinition` | `packages/coding-agent/src/core/extensions/types.ts` | Schema (`typebox`) + execute + render contract every tool implements |

## How it works

1. `createAgentSession` registers built-in tools via
   `packages/coding-agent/src/core/sdk.ts`; only `ipython` is enabled by default
   (`ToolName = "ipython"`), with `tools` allowlists or extension tools adding more.
2. The model emits a typed call (typebox schema). `wrapToolDefinition` attaches
   result rendering used by the TUI and HTML export.
3. `ipython` executes a cell through `KernelManager.execute`
   (`packages/coding-agent/src/core/kernel/index.ts`). Cells may be plain Python or
   `%%bash` (parsed by `packages/coding-agent/src/core/tools/ipython-cell-code.ts`).
   Results carry stdout/stderr, `execute_result` text, diffs, attachments, and agent
   messages captured from kernel `display_data` MIME payloads.
4. `bash` spawns through `BashOperations.exec` with process-tree kill tracking
   (`packages/coding-agent/src/utils/shell.ts`) and streams output through
   `OutputAccumulator` into truncation.
5. `edit` validates a single unique occurrence of `old_str` (or replaces all when
   flagged), computes the diff via `packages/coding-agent/src/core/tools/edit-diff.ts`,
   and runs inside `withFileMutationQueue`.
6. Extensions can intercept calls via `BashToolCallEvent`, `IpythonToolCallEvent`,
   `EditToolCallEvent` (spawn hooks, permission gates) dispatched by
   `packages/coding-agent/src/core/extensions/runner.ts`.

```mermaid
graph TD
    Model["Model tool call"] --> Wrap["wrapToolDefinition"]
    Wrap --> IP["ipython"]
    Wrap --> Bash["bash"]
    Wrap --> Edit["edit"]
    IP --> KM["KernelManager.execute"]
    Bash --> BO["BashOperations.exec"]
    Edit --> FMQ["withFileMutationQueue"]
    FMQ --> Disk["workspace files"]
    IP --> MIME["display_data MIME: diffs, attachments, agent messages"]
    MIME --> Events["ToolResultEvent -> session events"]
    Bash --> Events
    Edit --> Events
```

## Integration points

- Kernel lifecycle: [coding-agent kernel](packages--coding-agent--kernel).
- Extension interception and custom tools:
  [skills and extensions](packages--coding-agent--skills-and-extensions).
- Fleet consumption: `web/server/src/prime-bridge.ts` gates prompts on kernel readiness
  via `IpythonKernelProvisioner.ensure()`; see
  [packages/web-server](packages--web-server).

## Entry points for modification

Vendored — upstream only. Tool contracts surface in the public SDK exports of
`packages/coding-agent/src/index.ts` (`createBashTool`, `createEditTool`,
`createIpythonTool`, `IpythonKernelProvisioner`); changes there require an adapter
review in `web/server`.

## Key source files

| File | Contents |
|---|---|
| `packages/coding-agent/src/core/tools/index.ts` | Barrel + `createAllToolDefinitions` |
| `packages/coding-agent/src/core/tools/ipython.ts` | Default tool, RLM bootstrap injection |
| `packages/coding-agent/src/core/tools/bash.ts` | Shell tool + spawn hooks |
| `packages/coding-agent/src/core/tools/edit.ts` | String-replacement editor |
| `packages/coding-agent/src/core/tools/truncate.ts` | Shared truncation limits |
