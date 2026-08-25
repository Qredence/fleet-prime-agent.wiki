# Glossary

Terms used across this wiki and in the codebase.

## Product and repo

- **Fleet Prime / fleet-prime**: the Qredence product; also the launcher command (`fleet-prime.sh`).
- **Prime Agent**: the upstream engine (`PrimeIntellect-ai/prime-agent`) vendored under `packages/`.
- **Upstream sync**: replacing vendored dirs with a new release tag via `scripts/sync-upstream.mjs --apply <tag>`; pinned by the `UPSTREAM` manifest.
- **Engine / vendored code**: anything under `packages/` or `prime-agent-runtime/`. Never edited locally.

## Web stack

- **web/app**: TanStack Start host; routes, client hooks.
- **web/design**: component library (chat shell, tool cards, OpenUI components).
- **web/server**: Node adapter; the only web package allowed to import engine code (`@earendil-works/*`).
- **web/protocol**: shared wire contract (`ChatStreamEvent`, Zod schemas).
- **PrimeBridge**: per-process singleton in `web/server/src/prime-bridge.ts` binding HTTP to `AgentSession`s; owns ring buffers and pending dialogs.
- **event-mapper**: pure translation layer from engine events to protocol frames (`web/server/src/event-mapper.ts`).
- **NDJSON turn stream**: newline-delimited JSON response of `POST /api/chat`; authoritative during an active turn.
- **Ring buffer**: 500-frame per-session event log enabling SSE replay via `Last-Event-ID`.
- **Pending dialog**: a `confirm/select/input` request parked server-side (60s timeout) awaiting `POST /api/chat/question`.
- **Plan presentation**: persisted plan card state bridging engine plan tools and UI controls (`managed-plan-presentations.ts`).

## Engine

- **AgentSession**: one agent conversation with its tools, skills, providers; created by `createAgentSession({cwd})`.
- **AgentConnection**: the client-side seam between front ends (TUI, daemon, RPC) and the runtime; all commands and events flow through it. See `CONTEXT.md`.
- **SessionView**: read-only serializable projection of a session.
- **SessionManager**: persistence of JSONL transcripts, resume, fork, listing.
- **RLM (Recursive Language Model)**: subagent recursion; depth-limited by `rlm-max-depth.ts`, executed kernel-side by `prime-agent-runtime/`.
- **Kernel**: managed Jupyter/IPython kernel (`src/core/kernel/`) used for Python execution and RLM harnesses.
- **Skills**: executable markdown resources loaded by `src/core/skills.ts`.
- **Extensions**: JS modules hooking agent behavior via `src/core/extensions/runner.ts`.
- **Refinement**: `/refine` self-improvement loop under `src/core/refinement/`.
- **Daemon**: headless supervisor process exposing sessions over RPC (`src/modes/daemon/`).
- **Tool cards**: UI rendering convention where each tool call becomes a typed frame like `tool-IPython`.

## Wire types

- **`ChatStreamEvent`**: protocol frame union in `web/protocol/src/chat-protocol.ts` (message deltas, tool parts, state, questions).
- **`tool-*` frames**: PascalCase-named tool part types produced by event-mapper (`IPython` special-cased for casing).
- **`state: resync-required`**: frame telling the client to refetch full session state after SSE overflow.
