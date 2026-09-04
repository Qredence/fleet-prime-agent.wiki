# Glossary

Fleet uses a small set of terms across the browser, adapter, and launcher
packages. The source definitions live in the paths listed in each entry.

| Term | Meaning |
| --- | --- |
| **Fleet** | The Qredence product/interface layer in this repository. It owns the browser product, server adapter, protocol, design system, and launcher. |
| **Prime Agent** | The external stock execution engine consumed through the pinned tarball in `PRIME_AGENT_RUNTIME.json`. |
| **PrimeBridge** | The process-local coordinator in `web/server/src/prime-bridge.ts` that binds sessions to connections, listeners, dialogs, replay, and sidecars. |
| **AgentConnection** | The supported runtime seam used by Fleet instead of exposing a mutable upstream session to browser code. |
| **Daemon runtime** | The code in `web/server/src/daemon-runtime.ts` that probes, starts, attaches to, and calls the local Prime Agent daemon. |
| **ChatStreamEvent** | The browser-safe union in `web/protocol/src/chat-protocol.ts` used by both active-turn NDJSON and session SSE. |
| **NDJSON** | Newline-delimited JSON. `POST /api/chat` uses one JSON frame per line for an active turn. |
| **SSE** | Server-sent events. `GET /api/chat/events` carries live session updates and bounded replay. |
| **Stream generation** | The server-side identity for one SSE event stream. A cursor is valid only within its generation. |
| **Resync** | The recovery path used when a browser cursor is older than the in-memory replay buffer. The browser reloads the session snapshot and sidecars. |
| **Presentation** | Fleet-owned, validated UI state stored next to a session transcript. It includes session metadata, goal, recap, artifacts, RLM children, and refinements. |
| **Plan presentation** | A Fleet sidecar keyed to an assistant message that preserves Plan-mode todo and decision state across hydration. |
| **Sidecar** | Persisted Fleet state kept separate from the upstream transcript, such as `presentation.json` or `presentations.json`. |
| **RLM** | Recursive language-model execution. Fleet presents the child-session tree through typed presentation state. |
| **Artifact run** | A presentation record for durable bash, IPython, MCP, RLM, recap, refinement, compaction, diff, or OpenUI output. |
| **OpenUI artifact** | A generated HTML document validated by `web/protocol/src/openui-artifact.ts` before storage and rendering. |
| **Project** | A server-registered local directory. `ProjectRegistry` in `web/server/src/project-registry.ts` associates projects with session IDs. |
| **Session** | An upstream Prime Agent conversation and transcript, addressed through a Fleet project and browser session metadata. |
| **Managed kernel** | The per-workspace IPython environment whose readiness is reported by `web/server/src/handlers/health.ts`. |
| **Right panel** | A docked Fleet surface such as resources, workspace, artifacts, REPL, session insights, or subagents. |
| **Fleet contract** | The Zod-first request and response boundary in `web/protocol/src/fleet-contract.ts`. |
| **Runtime pin** | The package URL and checksum in `PRIME_AGENT_RUNTIME.json`, synchronized with package manifests and lockfile entries. |
| **Changeset** | A release intent file consumed by Changesets. User-visible changes to `@qredence/fleet` require one unless they are exempt by repository policy. |

For data-shape details, see [data models](reference--data-models). For
transport meaning, see [streaming chat](features--streaming-chat).
