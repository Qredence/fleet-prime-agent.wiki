# coding-agent SDK

Active contributors: Mario Zechner, kt, Seth Karten

## Purpose

The programmatic surface of `@earendil-works/pi-coding-agent`: build and drive
`AgentSession`s without the CLI. The fleet's `web/server` is built entirely on this
surface, so its stability is the engine-to-adapter contract.

## Directory layout

```
packages/coding-agent/src/
├── index.ts                        # public exports (session, tools, skills, extensions, modes, components)
├── core/sdk.ts                     # createAgentSession + re-exports of runtime/services factories
├── core/agent-session-services.ts  # createAgentSessionServices / createAgentSessionFromServices
├── core/agent-session-runtime.ts   # createAgentSessionRuntime + AgentSessionRuntime kinds
├── core/agent-session-config.ts    # AgentSessionRuntimeConfig merging
├── modes/index.ts                  # run modes for embedding: rpc, print, daemon client types
├── modes/rpc/rpc-extension-ui-context.ts   # ExtensionUIContext over RPC frames
├── modes/agent-connection/in-process-agent-connection.ts  # seam without a daemon
└── examples/
    ├── sdk/01-minimal.ts ... 13-session-runtime.ts   # graduated SDK recipes (+ README.md)
    └── extensions/                                    # extension authoring examples
```

## Key abstractions

| Abstraction | File | Role |
|---|---|---|
| `createAgentSession(options)` | `packages/coding-agent/src/core/sdk.ts` | One-call factory: auth storage, model registry, settings, resource loader, MCP manager, session manager; returns `{ session, extensionsResult, modelFallbackMessage? }` |
| `CreateAgentSessionOptions` | `packages/coding-agent/src/core/sdk.ts` | `cwd`, `agentDir`, model/thinking/scopedModels, `tools` allowlist, `noTools`, `customTools`, `resourceLoader`, `mcpManager`, `sessionManager`, `autonomous` |
| `createAgentSessionServices` / `FromServices` | `packages/coding-agent/src/core/agent-session-services.ts` | Share one services bundle across sessions; per-session knobs (`includeGoals`, `prewarmIpythonKernel`, `rlmDepth`, `serializedRefine`) |
| `createAgentSessionRuntime` | `packages/coding-agent/src/core/agent-session-runtime.ts` | Runtime wrapper with metadata/kind used by daemon workers and fleet |
| `AgentSession` | `packages/coding-agent/src/core/agent-session.ts` | `prompt()`, `abort()`, `compact()`, `setModel`, event subscription |
| `AgentSessionEvent` | `packages/coding-agent/src/core/agent-session.ts` | Union streamed to listeners; mapped by adapters into UI frames |
| `ExtensionUIContext` | `packages/coding-agent/src/core/extensions/types.ts` | select/confirm/input/notify/widgets/status — each host mode supplies an implementation |
| `IpythonKernelProvisioner` | `packages/coding-agent/src/core/tools/ipython.ts` | Kernel boot gate consumed by hosts that need readiness before prompting |

## How it works

1. Minimal path: `const { session } = await createAgentSession()` resolves defaults
   (`process.cwd()`, `~/.prime/agent`, settings-driven model). See
   `packages/coding-agent/examples/sdk/01-minimal.ts`.
2. Full-control path: construct `AuthStorage`, `ModelRegistry`, `SettingsManager`,
   `DefaultResourceLoader`, `SessionManager` yourself (or via
   `createAgentSessionServices`) and pass them in — this is what both the CLI's
   `main()` and fleet's bridge do.
3. Prompt loop: attach a listener for `AgentSessionEvent`s, call
   `session.prompt(text)`, await completion; abort via `session.abort()`; long
   contexts compact through `session.compact()`.
4. Tools: extend via `customTools: ToolDefinition[]` or restrict with `tools`;
   kernel-dependent tools need `IpythonKernelProvisioner.ensure()` first.
5. UI: provide an `ExtensionUIContext`. Headless hosts implement dialogs as async
   request/response records — exactly how `web/server` forwards them to browsers.

```mermaid
graph TD
    Host["web/server PrimeBridge"] -->|"createAgentSessionServices"| Svc["AgentSessionServices"]
    Svc -->|"createAgentSessionFromServices"| AS["AgentSession"]
    Host -->|"ensure()"| Prov["IpythonKernelProvisioner"]
    AS -->|"events"| Mapper["event-mapper -> protocol frames"]
    Ext["extensions"] -->|"ExtensionUIContext dialogs"| PDR["PendingDialogRegistry"]
    PDR -->|"SSE to browser"| Browser["web/app"]
```

## Integration points

- **Fleet adapter contract** (`web/server/src/prime-bridge.ts`): imports
  `AuthStorage`, `createAgentSessionServices`, `createAgentSessionFromServices`,
  `IpythonKernelProvisioner`, `SessionManager`, and types
  (`AgentSession`, `ExtensionUIContext`, `SessionEntry`, `Theme`,
  `WorkingIndicatorOptions`). Event translation happens in
  `web/server/src/event-mapper.ts`; wire shapes in
  `web/protocol/src/chat-protocol.ts`. Details:
  [packages/web-server](packages--web-server) and
  [features/streaming-chat](features--streaming-chat).
- When an upstream sync touches these exports, update `web/server` in the same PR
  (rule in root `AGENTS.md`).
- Alternative embedding: `runRpcMode` / `RpcClient`
  (`packages/coding-agent/src/modes/rpc/`) or the daemon route
  ([coding-agent daemon](packages--coding-agent--daemon)).

## Entry points for modification

Vendored — upstream only. Fleet-side seams: the bridge implementation and dialog
registry under `web/server/src/`; contract documentation under
`web/docs/architecture/fleet-adapter-contract-v1.md`.

## Key source files

| File | Contents |
|---|---|
| `packages/coding-agent/src/index.ts` | Complete public export list |
| `packages/coding-agent/src/core/sdk.ts` | `createAgentSession` + options (~390 lines) |
| `packages/coding-agent/src/core/agent-session-services.ts` | Services bundle factories |
| `packages/coding-agent/examples/sdk/README.md` | Recipe index (13 samples) |
| `packages/coding-agent/examples/extensions/README.md` | Extension example index (~70 samples) |
