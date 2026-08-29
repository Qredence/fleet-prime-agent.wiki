# Glossary

Project-specific terms and vocabulary. Definitions trace to the files that implement them.

## Product and distribution

| Term | Meaning |
| --- | --- |
| **Fleet Prime / Fleet Prime Agent** | This product: the web workspace plus launcher built around the pinned Prime Agent runtime. Repo `Qredence/fleet-prime-agent`. |
| **fleet-agent** | The launcher binary (`packages/fleet-prime/bin/fleet-prime.mjs`). Serves the production web bundle; `fleet-agent agent` forwards to the stock CLI. |
| **Prime Agent** | The upstream engine (`PrimeIntellect-ai/prime-agent`). Consumed as a stock release tarball; never vendored or patched here. |
| **Runtime pin** | `PRIME_AGENT_RUNTIME.json`: the tarball URL, version, and SHA-256 of the engine release. Verified by `scripts/check-prime-agent-runtime.mjs`. |
| **De-vendor migration** | The Aug 2026 change (commit `b31d4d8a5`, plan `plans/015-devendor-fleet-prime-web.md`) that deleted the vendored engine packages and switched to the pinned tarball. |
| **Source installer** | `install.sh` / `fleet-prime.sh install`: installs deps, builds the release, links the `fleet-agent` shim. Checked by `scripts/check-source-installer.mjs`. |

## Connection and sessions

| Term | Meaning |
| --- | --- |
| **AgentConnection** | The single client-side seam between any front end and the session runtime (see `CONTEXT.md`). All session state, events, and commands flow through it. |
| **DaemonAgentConnection** | Upstream connection implementation over the daemon's unix socket. Used by `web/server/src/daemon-runtime.ts`. |
| **InProcessAgentConnection** | Upstream in-process connection used for web-server tests via `web/server/src/connection-runtime.ts`. |
| **Daemon protocol identity** | `DAEMON_PROTOCOL_NAME@DAEMON_PROTOCOL_VERSION` exported by `prime-agent`. Fleet attaches only to a daemon whose hello message matches the pinned identity. |
| **PrimeBridge** | The `web/server/src/prime-bridge.ts` singleton: per-session registry, event dispatch, ring buffers, dialogs, kernel gate, presentation persistence. |
| **BridgeSession** | One live web session: its `AgentConnection`, mapper state, streaming flag, cache, and session path. |
| **Session presentation** | `PrimeAgentSessionPresentation`: userBash history, RLM tree, refinements, goals, artifact runs, reasoning summary. Persisted as `presentation.json` beside each transcript. |
| **Backend session command** | A slash command executed by the upstream `AgentSession` itself: `/compact`, `/refine`, `/goal`, `/autonomous` (`web/server/src/session-commands.ts`). |
| **Project** | A Fleet-level grouping of sessions bound to a directory. Opaque `ProjectId`s persisted in `~/.prime/agent/fleet-projects.json` by `web/server/src/project-registry.ts`. |
| **Directory token** | Time-limited (10 min) opaque token for browsing a directory when creating a project. Paths are never sent to the browser raw. |

## Wire protocol

| Term | Meaning |
| --- | --- |
| **ChatStreamEvent** | The frame type of both transports: `start`, `delta`, `tool`, `state`, `queue`, `plan`, `compaction`, `retry`, `reasoning`, `error`, `done`, `connected` (`web/protocol/src/chat-protocol.ts`). |
| **NDJSON turn stream** | `POST /api/chat` response: one JSON frame per line for a single turn. |
| **SSE replay channel** | `GET /api/chat/events?sessionId=`: EventSource for out-of-turn pushes, with ring-buffer replay via `Last-Event-ID`. |
| **Ring buffer** | Per-session in-memory buffer of the last 500 frames with monotonic `seq` numbers (`web/server/src/ring-buffer.ts`). |
| **resync-required** | Overflow signal: the SSE channel tells the client to rehydrate from `GET /api/chat/session`. |
| **adapterCapabilities** | Feature flags advertised in the `start` frame and the SSE `connected` frame; currently `reasoning-summary-v1`. |
| **FleetErrorEnvelope** | Structured error with `code` (e.g. `AUTH_CREDENTIAL_EXPIRED`, `KERNEL_CRASH`), optional `provider`, `isTerminal`, and a `remediation` action the UI can offer. |
| **PendingDialog** | A server-held `confirm`/`select`/`input`/`questions` dialog with a 60s timeout, answered via `POST /api/chat/question` (`web/server/src/pending-dialogs.ts`). |

## Presentation and features

| Term | Meaning |
| --- | --- |
| **reasoning-summary-v1** | The adapter contract's privacy capability: raw `thinking_delta` is suppressed everywhere; only controlled reasoning summaries reach the browser (`web/docs/architecture/fleet-adapter-contract-v1.md`). |
| **RLM** | Recursive Language Model: the engine's subagent mechanism. Fleet maps child sessions into a tree (`computeRlmExecutionTree` in `web/server/src/event-mapper.ts`). |
| **OpenUI artifact** | Model-generated HTML UI. Sanitized server-side with a strict CSP policy (`web/protocol/src/openui-artifact.ts`) and rendered sandboxed (`web/design/src/components/openui/`). |
| **Tool card** | A rendered tool-call part (`tool-IPython`, `tool-Bash`, `tool-Edit`, `tool-Plan…`, `tool-Question`, …) in the chat transcript (`web/design/src/components/agents/tools/`). |
| **Artifacts panel** | Right panel listing presentation artifacts and OpenUI HTML artifacts. |
| **Session insights panel** | Right panel summarizing session activity (goals, refinements, activity). |

## Engine concepts (upstream-owned)

| Term | Meaning |
| --- | --- |
| **AgentSession** | The upstream runtime session object behind a connection. |
| **SessionView** | Read-only serializable projection of a session (cwd, header, context tree). |
| **seedMessages** | Supported way to populate a fresh session with initial messages without a raw session handle. |
| **afterReplace** | Typed hook for client work immediately after a session swap (`newSession`/`fork`/`switchSession`). |
| **ExtensionUIContext** | The engine's UI callback surface (`confirm`, `select`, `input`, `notify`, …) that Fleet binds per session to produce `tool-Question` frames. |
| **IpythonKernelProvisioner** | Upstream provisioner for the managed IPython kernel; Fleet gates session creation on its readiness. |
| **SettingsManager / AuthStorage / ModelRegistry / DefaultResourceLoader** | Upstream config primitives Fleet wraps in `web/server/src/prime-config.ts`. |
