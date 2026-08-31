# Glossary

Terms used across this wiki, in the team's own vocabulary.

## Product and packaging

- **Fleet / Fleet Prime** — this repository and product: the web workspace plus launcher around the upstream engine.
- **Prime Agent (the engine)** — the upstream project (`PrimeIntellect-ai/prime-agent`) that provides the agent runtime: daemon, tools, providers. Fleet consumes it as a pinned dependency and adds the web tier. Engine behavior changes belong upstream.
- **`@qredence/fleet`** — the published npm package (from `packages/fleet-prime`), named fleet, shipping the `fleet-agent` and `fleet-prime` bin entries.
- **Launcher** — the bundled entrypoint (`fleet-agent`) that serves the web app and connects to the engine daemon.
- **Runtime pin** — `PRIME_AGENT_RUNTIME.json`: the engine version plus checksum-verified tarball URLs (R2 mirror) the package resolves as its runtime dependency. Verified by `check:runtime` and, in releases, with full tarball download (`PRIME_RUNTIME_VERIFY_TARBALL=1`).
- **Trusted publishing** — npm's OIDC-based publish flow. CircleCI mints an `NPM_ID_TOKEN` from its identity provider; no npm tokens are stored anywhere.
- **Provenance** — npm attestations about package origin. Not available from CircleCI; accepted trade-off documented in `docs/guides/releasing.md`.

## Web tier

- **`web/app`** — TanStack Start client application (`@prime-agent/web`). All browser code lives here.
- **`web/design`** — the design system package: components, hooks, styles.
- **`web/server`** — the server-side handler library (`@prime-agent/web-server`); its handlers are mounted by `web/app`'s API routes, and it is the only code allowed to import `prime-agent`.
- **`web/protocol`** — shared, Zod-typed contracts between client and server (the "chat protocol").
- **Chat protocol** — the normalized event/message format crossing the browser/server boundary; defined in `web/protocol/src/chat-protocol.ts`.
- **Session** — one agent conversation/workspace tracked by the engine; has a label, project, and presentation state. Not the same as a browser tab: sessions persist and are listed across page loads.
- **Workspace** — the local project directory a session operates in; the file tree and file endpoints serve it.
- **Project registry** — `web/server`'s record of known local projects workspaces can be launched for.
- **SSE (server-sent events)** — the reconnectable events channel (`GET /api/chat/events`), fed from the ring buffer and replayable via `Last-Event-ID`. The active turn itself streams as NDJSON frames on `POST /api/chat`.
- **Ring buffer** — bounded event history in `web/server` (`ring-buffer.ts`) that powers `sse-replay.ts`: reconnecting clients catch up without re-running turns.
- **Event mapper** — `web/server/src/event-mapper.ts`: converts daemon events into chat-protocol events.
- **Prime bridge** — `web/server/src/prime-bridge.ts`: the translation layer between HTTP requests and daemon commands.
- **Daemon runtime** — `web/server/src/daemon-runtime.ts`: lifecycle management of engine daemon processes.
- **Pending dialogs** — `web/server/src/pending-dialogs.ts`: queued engine confirmation dialogs awaiting a browser decision.

## UI concepts

- **Tool card** — the streaming UI for a tool call: arguments, status, output, and artifacts as they arrive.
- **OpenUI artifact** — generative-UI output rendered from an OpenUI schema (`web/protocol/src/openui-*`); produced by tools like `ui_render`.
- **Managed kernel** — a managed IPython kernel (`managed_plan_presentations`/kernel endpoints) attached to sessions for Python execution with plan presentations.
- **Managed attachments** — server-managed files attached to a turn, uploaded and referenced without baking them into prompts.
- **Session presentation** — engine-side rendering state for a session (editor panes, terminal, etc.) mirrored into the web UI.
- **Provider catalog** — `web/protocol/src/provider-catalog.ts`: the curated list of providers/models the UI offers, pattern-matched via `model-patterns.ts`.
- **Custom provider store** — user-added provider entries beyond the catalog (`web/server/src/custom-provider-store.ts`).

## Quality and release

- **Bundle contract** — `web/app/scripts/check-bundle-budget.mjs`: the client's eager graph must stay within a byte budget (352,192 bytes gzip baseline, 450 KB hard cap, 5% growth ratchet) and a file-count ratchet. Guards accidental eager-import regressions like the rolldown 1.2.5 re-chunking.
- **Release smoke test** — `scripts/check-web-release.mjs`: packs the tarball, installs it into an isolated directory, boots the launcher, and probes its HTTP endpoints.
- **Nightly sanity** — `nightly-sanity.yml`: after-hours validation run on the default branch.
- **7-day cooldown** — dependency updates require a 7-day-old release (`minimumReleaseAge: 10080` in `pnpm-workspace.yaml`, matched by Dependabot). Security fixes younger than that may override it explicitly.
- **Trust policy** — `trustPolicy: no-downgrade` supply-chain guard in `pnpm-workspace.yaml` with documented exclusions.
- **R2 mirror** — Qredence's tarball host for the pinned engine runtime.

## Agents and automation

- **Droid** — Factory's coding agent; the one maintaining this repo day to day (release chores, dependency work, wiki generation). House workflow: feature branch → PR → human merge.
- **QA suites** — `qa`, `qa-web-app`, `qa-cli`, `qa-tui` skills driving agent-browser and tmux/TUI automation against a running app.
