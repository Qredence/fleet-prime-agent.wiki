# Managed kernels

Active contributors: Zachary BENSALEM

## Purpose

The Prime Agent runtime can use a managed IPython kernel for analysis and
interactive file work. Fleet prewarms it without blocking session creation,
reports readiness through health, and presents IPython runs as artifacts and
REPL cells.

## Lifecycle

`PrimeBridge.ensureKernelReady` in
`web/server/src/prime-bridge.ts` caches one readiness promise and state per
cwd. It uses the upstream `IpythonKernelProvisioner` with a configurable
timeout. Session creation starts prewarming in the background; first IPython
use still owns the readiness failure path.

`web/server/src/handlers/health.ts` returns process uptime and the kernel
snapshot. `web/app/src/lib/pi/use-kernel-health.ts` polls the endpoint every
15 seconds. Kernel failures become typed remediation errors through
`web/server/src/event-mapper.ts` and `web/server/src/wrap-api-handler.ts`.

## Presentation

IPython tool events become `ipython` artifact runs in the session presentation.
`web/design/src/components/product/fleet-pi/pi/repl-panel.tsx` renders them as
numbered cells, while
`web/design/src/components/registry/beui/agents/tools/ipython-tool.tsx`
renders the structured input/output card.

```mermaid
graph TD
    Session["Session creation"] --> Prewarm["PrimeBridge.ensureKernelReady"]
    Prewarm --> Provisioner["IpythonKernelProvisioner"]
    Health["GET /api/health"] --> State["cached kernel state"]
    State --> Chip["Kernel status chip"]
    Tool["IPython tool"] --> Provisioner
    Tool --> Artifact["REPL/artifact presentation"]
```

## Entry points for modification

Change readiness caching or timeout handling in
`web/server/src/prime-bridge.ts`. Change the health projection in
`web/server/src/handlers/health.ts` and the client poller in
`web/app/src/lib/pi/use-kernel-health.ts`. Do not make ordinary tests call a
real provider or paid model.

## Key source files

| File | Purpose |
| --- | --- |
| `web/server/src/prime-bridge.ts` | Kernel readiness gate |
| `web/server/src/handlers/health.ts` | Health response |
| `web/server/src/event-mapper.ts` | Kernel/tool error classification |
| `web/app/src/lib/pi/use-kernel-health.ts` | Browser polling |
| `web/design/src/components/product/fleet-pi/pi/repl-panel.tsx` | REPL cells |
| `web/design/src/components/registry/beui/agents/tools/ipython-tool.tsx` | IPython card |
| `web/protocol/src/schemas/misc.ts` | Health schema |

See [session presentation](features--session-presentation) for durable IPython output.
