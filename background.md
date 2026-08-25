# Background

Active contributors: Mario Zechner, Zachary BENSALEM, kt

Fleet Prime Agent is two products in one repository: the upstream engine
(`PrimeIntellect-ai/prime-agent`) vendored verbatim under `packages/` and
`prime-agent-runtime/`, and the Qredence fleet product (web stack under `web/`,
tooling under `scripts/`). The decisions behind that split, the boundary
architecture, and the packaging model are documented here so future
contributors understand why the repo looks the way it does before changing it.

## Pages

| Page | Contents |
|---|---|
| [`background/design-decisions.md`](background--design-decisions) | The six load-bearing decisions: verbatim vendoring + sync discipline, the connection-seam architecture (ADR 0001), the npm/pnpm split, the in-process web bridge, the NDJSON+SSE double channel, and typed-frame tool cards. |
| [`cleanup-opportunities.md`](cleanup-opportunities) | Verified cleanup inventory: known TODOs, oversized files, stale artifact directories, and dependency-pin observations. |

## Where to go next

- History and origin stories: [`lore.md`](lore)
- System shape and data flow: [`overview/architecture.md`](overview--architecture)
- Engine internals: [`packages/coding-agent/index.md`](packages--coding-agent)
- The HTTP adapter layer: [`packages/web-server.md`](packages--web-server)
- Coding rules these decisions enforce: [`how-to-contribute/patterns-and-conventions.md`](how-to-contribute--patterns-and-conventions)

## Primary sources

The pages above summarize; these are authoritative:

- `AGENTS.md` — vendoring rules, sync commands, package-manager boundaries
- `CONTEXT.md` — the shared language, including anti-terms
- `docs/adr/0001-kill-interactivemode-localsessionhost.md` — the seam decision
- `web/docs/architecture/fleet-adapter-contract-v1.md` — adapter contract and event-mapping ledger
- `web/app/ARCHITECTURE.md` — web client architecture, including its honest "Gaps" section
