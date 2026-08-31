# Architecture

Fleet Prime Agent is a three-tier local application: a browser client, a local server that owns engine sessions, and the upstream Prime Agent daemon. Everything ships as one npm package, `@qredence/fleet`, whose launcher starts the server and serves the bundled client.

```mermaid
graph LR
    subgraph Browser
        APP[web/app client]
    end
    subgraph Local server ["web/server (launcher process)"]
        SRV[HTTP handlers + streams]
        BR[prime-bridge]
        DR[daemon-runtime]
    end
    subgraph Engine
        DAEM[prime-agent daemon]
        TOOLS[Tools: shell, files, browser]
    end

    APP -- "HTTP: NDJSON turns + SSE events" --> SRV
    SRV --> BR
    BR <--> DR
    DR -- "JSON daemon protocol" --> DAEM
    DAEM --> TOOLS
```

## Workspace packages

The repo is a pnpm 11 workspace with a single root `pnpm-lock.yaml` (the npm-era split was unified in PR #89; recovery steps if it regresses are in `docs/guides/web-interface.md`).

| Package | Import name | Responsibility |
| --- | --- | --- |
| `web/app` | `@prime-agent/web` | TanStack Start client: routing, chat UI, workspace views, settings |
| `web/design` | design system | Reusable components, hooks, and styles consumed by `web/app` |
| `web/server` | `@prime-agent/web-server` | Handler library the client's API routes mount; the only place that imports `prime-agent` |
| `web/protocol` | protocol package | Zod-typed contracts shared by client and server |
| `packages/fleet-prime` | `@qredence/fleet` | Published launcher: bins `fleet-agent`/`fleet-prime`, bundles `dist/web` |

Hard boundaries (enforced by review and tooling, documented in `AGENTS.md`):

- Browser code (`web/app`, `web/design`) talks HTTP only. It never imports `prime-agent`; `web/server` is the sole bridge.
- The engine is never vendored. `scripts/check-prime-agent-runtime.mjs` verifies the pinned tarball (`PRIME_AGENT_RUNTIME.json`, engine 0.8.1 from Qredence's R2 mirror) before builds and releases.
- No inline imports in the client except lazy chunk boundaries required by the bundle contract.

## Data flow of a chat turn

```mermaid
sequenceDiagram
    participant B as Browser (web/app)
    participant S as Server (web/server)
    participant D as Daemon (prime-agent)
    B->>S: POST /api/chat (chat protocol)
    S->>D: bridge command (daemon protocol)
    loop streaming
        D-->>S: session events (tool calls, output, reasoning)
        S-->>S: event-mapper normalizes to chat protocol
        S-->>B: NDJSON frame (turn stream) + SSE event (ring-buffered for replay)
    end
    D-->>S: turn complete
    S-->>B: final status
```

Session events stream from the daemon through `event-mapper.ts`, which converts engine-specific events into the typed chat protocol, and out to the browser two ways: the active turn is an NDJSON stream on `POST /api/chat`, while the SSE channel `GET /api/chat/events` (fed from a ring buffer, replayable via `Last-Event-ID` with `sse-replay.ts`) keeps every client's view current and lets reconnecting clients catch up without re-running turns. The HTTP routes themselves live in `web/app/src/routes/api/` (TanStack Start file routes), which mount the handler functions `web/server` exports. The client renders normalized events as streaming tool cards, artifacts, and session presentations.

## Build and release shape

`scripts/build-web-release.mjs` builds the client (Vite 8 / rolldown, subject to the eager-graph bundle contract) and bundles the server with esbuild into `packages/fleet-prime/dist/web`. The published package pins its runtime deps as tarball URLs from `PRIME_AGENT_RUNTIME.json`, so an install pulls the exact engine build. See [release pipeline](deployment--release-pipeline).

## CI layout

- GitHub Actions: `ci.yml` (build + check, web tests) on pushes and PRs to main, `nightly-sanity.yml`, `changelog-fragment.yml` for PRs, Dependabot with a 7-day cooldown (`minimumReleaseAge: 10080` minutes).
- CircleCI: `ci` workflow mirrors the checks; the `release` workflow is triggered by `v*` tags and performs the npm publish (OIDC trusted publishing) and the GitHub release.

See [how we monitor](how-to-monitor) for health checks, and [design decisions](background--design-decisions) for the rationale behind the boundaries above.
