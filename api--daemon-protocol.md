# Daemon protocol

**Active contributors:** Zachary BENSALEM

## What the daemon exposes (as Fleet uses it)

The Prime Agent runtime ships a per-user daemon: a long-lived engine process that owns sessions on a local Unix socket. Fleet consumes it exclusively through the public SDK surface of the pinned `prime-agent` package — never through private internals. The parts Fleet uses:

- **Identity handshake.** `DaemonClient.connect(socketPath)` followed by `waitForHello()` returns the daemon's protocol identity. Fleet accepts a daemon only when its identity equals `DAEMON_PROTOCOL_NAME@DAEMON_PROTOCOL_VERSION` exactly — the constants imported from the pinned `prime-agent` package — so a newer or unrelated daemon that happens to own the socket is never mistaken for the pinned one (`matchesPinnedDaemon` in `web/server/src/daemon-runtime.ts`).
- **Session worker requests.** Four request types cross the wire:
  - `{ type: "create", sessionPath?, config, lifecycle: "resident" }` — create or reopen a worker; the response carries the session summary (`activeSessionId`, `sessionFile`).
  - `{ type: "list", all: true, sessionDir, cwd? }` — enumerate persisted sessions in a store.
  - `{ type: "kill", activeSessionId }` — stop a worker (used before reopening with a changed system prompt, and on terminate).
  - `{ type: "delete_saved_session", sessionPath }` — delete a persisted transcript through the daemon catalog without an active session context.
- **Streaming turns.** `AgentConnection.promptAndWait(text, { images, streamingBehavior, queueIfBusy })` resolves when the turn settles (steers, follow-ups, and queued session commands included); `steer`, `followUp`, `abort`, and `waitForIdle` cover interruption and admission control.
- **Session state and transcript.** `getState`, `getMessages`, `getSessionTree`, `getSessionHeader`, `getSystemPrompt`, `getSessionStats`, `setModel`, `setThinkingLevel`, `setServiceTier`, `setSessionName`, `exportToHtml`/`exportToJsonl`, `reload`, `navigateTree`, `deleteSavedSession`.
- **Extension UI dialogs.** The daemon forwards `extension_ui_request` connection events (`select`, `confirm`, `input`, `questions`/`ask_question`, `editor`, `notify`, `setStatus`); Fleet answers through `connection.respondToExtensionUiRequest(request.id, ...)` after surfacing a `tool-Question` card.
- **Session events.** `session_event` (lifecycle: `agent_start`/`agent_end`, `turn_start`/`turn_end`, `compaction_start`/`compaction_end`, `auto_retry_*`, `rlm_child_update`, `bash_*`, `refine_*`, `goal_update`, `recap_update`, …), plus the connection-level `session_replaced`, `session_resynced`, `side_question_event`, `extension_ui_request`, `extension_error`, `closed`, and `connection_status`. All of these are translated to browser frames by the [event mapper](packages--web-server--event-mapper).

## Discovery, spawn, and attach

`web/server/src/daemon-runtime.ts` implements the whole flow:

1. **Socket discovery.** The default socket comes from `defaultDaemonSocketPath()` — the per-user path documented in `docs/guides/web-interface.md` as `$TMPDIR/prime-agent-<UID>/daemon.sock`. A daemon already there (started by the TUI, say) is used if and only if the probe passes.
2. **Probe.** `probeDaemon` connects with a 1 s timeout (`DAEMON_PROBE_TIMEOUT_MS`) and checks the hello identity. Compatible → attach; incompatible → hard error telling the operator to stop the non-pinned daemon; unreachable → spawn.
3. **Spawn.** Fleet launches `node <pinned prime-agent>/dist/bundle/cli.js --mode daemon --daemon-socket <socket>` (`daemonCliEntrypoint` resolves the CLI inside the pinned runtime), detached and unref'd, then polls the probe every 50 ms until the 30 s deadline (`DAEMON_STARTUP_TIMEOUT_MS`). Per-socket startup promises dedupe concurrent boot attempts.
4. **Attach.** `client.request({ type: "create", ... })` opens (or reopens) the worker; `DaemonAgentConnection.attach(client, activeSessionId, { recoverDaemon, supportsExtensionUi: true, sendClientEnv: false })` binds the connection, with `recoverDaemon` re-running the boot flow if the daemon dies mid-session.
5. **Reconfiguration.** The daemon protocol fixes `appendSystemPrompt` at worker creation, but Fleet toggles the OpenUI prompt per request. `createReconfigurableConnection` therefore wraps the connection in a proxy that, at the next safe idle boundary, disposes the current worker, kills it, reopens the same persisted session file with the new prompt, and resubscribes every listener — the bridge's subscriptions survive the swap.
6. **Session directory.** `sessionDirectoryForCwd` resolves the effective store: `PRIME_AGENT_SESSION_DIR` or `PRIME_AGENT_CODING_AGENT_SESSION_DIR` env override, else the settings-configured session dir, else `<agent dir>/sessions` — matching the CLI so Fleet and the TUI always see the same sessions.

## What Fleet deliberately does not use

- The in-process connection adapter in production: it exists only behind the bridge's `connectionFactory` test seam (`web/server/src/in-process-test-connection.ts`, `connection-runtime.ts`).
- No vendoring, patching, or republishing of the engine — the daemon protocol, like all engine behavior, belongs upstream.
- TUI-only affordances: `update`, `fullscreen`, and `quit` slash commands, Gist upload for `share`, and terminal UI context (the web `ExtensionUIContext` proxy throws for unsupported methods).

## Upstream-change policy

The daemon protocol is upstream-owned. `docs/guides/upstream-runtime.md` is the rulebook: when a pinned runtime upgrade changes the protocol or schema revision, review the adapter contract (`web/docs/architecture/fleet-adapter-contract-v1.md`), update `web/server`, and run the daemon-runtime and bridge parity tests in the same PR. Never patch upstream code inside this repository.

## Key source files

| File | Role |
| --- | --- |
| `web/server/src/daemon-runtime.ts` | Probe/spawn/attach, session requests, reconfigurable connection, `listDaemonSessions`, `deleteDaemonSavedSession`. |
| `web/server/src/prime-bridge.ts` | The only daemon client: session registry, event subscription, dialogs, forks, presentation persistence. |
| `web/server/src/event-mapper.ts` | Daemon/session events → browser frames. |
| `web/server/src/prime-config.ts` | `agentDir`, settings, auth, model registry, project registry — the config seam shared with the daemon. |
| `docs/guides/upstream-runtime.md` | Upgrade and advisory policy for the pinned runtime. |

## Where next

- [Web API](api--web-api) — the browser-facing half of the same data.
- [Web server prime-bridge](packages--web-server--prime-bridge) — the bridge internals.
- [Web server daemon-runtime](packages--web-server--daemon-runtime) — deeper dive on the module above.
- [Dependencies](reference--dependencies) — how the runtime pin makes this protocol version exact.
