# daemon-runtime: daemon lifecycle and connections

## Active contributors

- Zachary BENSALEM

## Purpose

`web/server/src/daemon-runtime.ts` owns the lifecycle of the shared local Prime daemon process and of the per-session worker connections the web server holds. It spawns the pinned engine CLI in daemon mode when no compatible daemon owns the socket, verifies the daemon speaks exactly the protocol version this runtime was built against, attaches `AgentConnection`s to resident session workers, and exposes the session catalog operations (list, delete) the bridge and handlers need.

The engine never runs in the web process. One daemon process serves all Fleet sessions; each open session maps to one resident daemon worker identified by its `activeSessionId`.

## Key abstractions

- `WebAgentConnectionOptions` — `cwd`, optional `sessionPath`, optional `thinkingLevel`, and the `openUIPrompt` state (`enabled`, `mode`, `prompt`, `artifact?`).
- `WebAgentConnection` — what the factory returns: `connection` (`AgentConnection`), the `openUIPrompt` state, optional `bindUiContext` (test adapter only), `setOpenUIPrompt` (daemon reconfiguration), `terminate` (kill the daemon worker), and `deleteSessionFile` (catalog delete without an active session).
- `WebAgentConnectionFactory` — injectable factory type; production is `createDaemonWebAgentConnection`, tests use `createInProcessTestAgentConnection` from `web/server/src/in-process-test-connection.ts`.
- `DaemonClient` / `DaemonAgentConnection` / `defaultDaemonSocketPath` — upstream daemon SDK types imported from `prime-agent`.
- `DAEMON_PROTOCOL_NAME` / `DAEMON_PROTOCOL_VERSION` — the pinned protocol identity checked on every hello.
- `ensureFleetDaemonRunning` — memoized (per socket path) spawn-or-verify.
- `sessionDirectoryForCwd` — resolves the effective session store for a cwd.
- `createReconfigurableConnection` — a `Proxy` over `AgentConnection` that survives worker replacement.
- `listDaemonSessions` / `deleteDaemonSavedSession` — catalog operations over short-lived `DaemonClient` connections.

## How it works

### Spawn, probe, and attach

```mermaid
sequenceDiagram
    participant Web as web/server
    participant E as ensureFleetDaemonRunning
    participant P as probeDaemon
    participant D as Prime daemon
    participant W as daemon worker

    Web->>E: ensureFleetDaemonRunning(cwd)
    E->>P: probe socket
    P->>D: DaemonClient.connect + waitForHello (1s each)
    alt compatible hello
        P-->>E: compatible
    else no daemon
        P-->>E: unreachable
        E->>D: spawn node bundle/cli.js --mode daemon --daemon-socket <path>
        Note over D: detached, stdio ignored, unref
        loop poll every 50ms until 30s deadline
            E->>P: probe socket
        end
    else wrong identity
        P-->>E: incompatible (error out)
    end
    Web->>D: DaemonClient request { type: "create", config, lifecycle: "resident" }
    D->>W: start/attach resident worker
    D-->>Web: SessionSummary (activeSessionId, sessionFile)
    Web->>D: DaemonAgentConnection.attach(activeSessionId)
```

Details that matter:

- `daemonCliEntrypoint()` resolves the installed `prime-agent` package via `import.meta.resolve` and appends `bundle/cli.js` — the daemon is always the pinned runtime tarball, never a vendored copy.
- `matchesPinnedDaemon` accepts only `hello.protocol.name === DAEMON_PROTOCOL_NAME && version === DAEMON_PROTOCOL_VERSION`. A socket owned by a newer or unrelated daemon is never mistaken for ours; the caller gets a "non-pinned daemon" error telling them to stop it or configure a different socket.
- Startup constants: `DAEMON_STARTUP_TIMEOUT_MS` 30s, `DAEMON_PROBE_TIMEOUT_MS` 1s, `DAEMON_POLL_DELAY_MS` 50ms. Failed startup attempts are retryable — the memoized promise in `daemonStartupPromises` is removed when it settles.
- `connectFleetDaemon` re-verifies the hello on every connection and closes the client on refusal.
- `runtimeConfig` builds `AgentSessionRuntimeConfig`: `cwd`, `agentDir`, `sessionDir`, `telemetryDisabled: true`, optional `thinking`, and `appendSystemPrompt: [openUIPrompt.prompt]` when OpenUI is enabled.
- `openDaemonConnection` sends the daemon request `{ type: "create", sessionPath?, config, lifecycle: "resident" }` and attaches with `DaemonAgentConnection.attach(client, activeSessionId, { closeClientOnDispose: true, recoverDaemon, sendClientEnv: false, supportsExtensionUi: true })` — `recoverDaemon` re-runs `ensureFleetDaemonRunning`, so a daemon crash is repaired on the next operation.

### Project workspace binding

Sessions bind to workspaces through the resolved session store, not through Fleet's project registry: `sessionDirectoryForCwd(cwd)` returns, in order, `$PRIME_AGENT_SESSION_DIR` or `$PRIME_AGENT_CODING_AGENT_SESSION_DIR` (tilde-expanded, resolved against cwd), the cwd's `SettingsManager.getSessionDir()`, else `<agentDir>/sessions` where `agentDir` is `getAgentDir()` from the engine. Returning an explicit default prevents a daemon first started with a one-off `--session-dir` from making that private directory visible to Fleet. Project identity (which Fleet project a session belongs to) is layered on top by `ProjectRegistry` in `web/server/src/project-registry.ts`; `sessionDirectoryForCwd` is also the path-math the bridge uses to validate that a resumed transcript lives inside the configured store.

### Reconnection and reconfiguration

The daemon protocol pins `appendSystemPrompt` when a worker is created, but Fleet toggles the OpenUI prompt per request. `createReconfigurableConnection` wraps the attached connection in a `Proxy` that makes replacement invisible to the bridge:

- `subscribe` and `onBeforeSessionInvalidate` registrations are tracked and transparently re-bound whenever the underlying connection is replaced.
- `setOpenUIPrompt(next)` enqueues a reconfiguration on a per-connection tail (`reconfigureTail`): `waitForIdle` -> read current state -> `dispose()` -> daemon `kill` for the old `activeSessionId` -> `openDaemonConnection` again with the same persisted `sessionPath` (carrying the current thinking level) and the new prompt -> `resubscribe()` listeners.
- `dispose()` stops reconfiguration first, then disposes the current connection.
- `terminate()` sends the daemon `kill` for the current `activeSessionId`; `deleteSessionFile(path)` issues `{ type: "delete_saved_session", sessionPath }`.

So "reconnection" has two layers: the SDK's `recoverDaemon` rebuilds the daemon client after a daemon restart, and the reconfiguration wrapper rebuilds the worker itself when the session's system prompt must change.

### How sessions map to daemon instances

| Concept | Where it lives | Identity |
| --- | --- | --- |
| Prime daemon | One shared OS process per user/socket | socket path from `defaultDaemonSocketPath()` |
| Session worker | Resident child session inside the daemon | `activeSessionId` from the `create` response |
| Fleet `BridgeSession` | `PrimeBridge` map in the web process | persisted `sessionId` + `sessionPath` |
| Transcript | `<sessionDir>/<sessionId>.jsonl` | written only by the daemon |

The web process only ever holds attached clients. If the web process dies, workers keep running; if a worker is killed, the bridge's next call surfaces a daemon error that `wrapApiHandler` renders as `NETWORK_DISCONNECTED`.

### Catalog operations

- `listDaemonSessions(cwd?)` — connects, sends `{ type: "list", all: true, sessionDir, cwd? }`, validates every row with `isSessionSummary` (`id`, `sessionId`, `cwd` strings), and returns `SessionSummary[]`. The default cwd is `getPrimeConfig().defaultCwd`.
- `deleteDaemonSavedSession(cwd, sessionPath)` — sends `{ type: "delete_saved_session", sessionPath }` and returns the engine result. Used both by normal session deletion and by the "listed but unresumable transcript" cleanup path in the bridge.

## Integration points

- [prime-bridge](packages--web-server--prime-bridge) — consumes the factory and catalog functions (`connectionFactory`, `sessionLister`, `sessionFileDeleter` seams) and reuses `sessionDirectoryForCwd` for transcript store containment checks.
- [daemon protocol](api--daemon-protocol) — the wire contract (`hello` identity, `create`/`list`/`kill`/`delete_saved_session` requests) this module speaks.
- [chat protocol](packages--web-protocol) — `OpenUIPromptMode` for the prompt state carried into worker creation.
- `PRIME_AGENT_RUNTIME.json` — governs the pinned tarball version this module resolves at runtime; `web/server/package.json` carries the matching URLs.

## Entry points for modification

- Different socket or session store: `sessionDirectoryForCwd` and the `defaultDaemonSocketPath()` default in `connectFleetDaemon`.
- New daemon request types: follow the `connectFleetDaemon -> client.request -> validate response -> finally client.close()` pattern used by the catalog functions.
- Changing worker creation defaults: `runtimeConfig` (telemetry, thinking, appendSystemPrompt).
- Protocol identity changes arrive only through a pinned runtime upgrade (`PRIME_AGENT_RUNTIME.json` + `web/server/package.json`), since the constants come from the `prime-agent` package.
- Test adapter: `web/server/src/in-process-test-connection.ts` builds an `InProcessAgentConnection` over `createAgentSessionRuntime` with `appendSystemPromptOverride` for OpenUI — see also `web/server/src/connection-runtime.ts`.

## Key source files

| File | Purpose |
| --- | --- |
| `web/server/src/daemon-runtime.ts` | Spawn/probe/attach, reconfigurable connection proxy, catalog operations. |
| `web/server/src/in-process-test-connection.ts` | Test-only in-process connection factory over a real `AgentSession`. |
| `web/server/src/connection-runtime.ts` | `runtimeHostFor` shim for `AgentSessionRuntime`. |
| `web/server/src/prime-config.ts` | `agentDir`, settings, and default cwd used by `sessionDirectoryForCwd` and `runtimeConfig`. |
| `web/server/src/prime-bridge.ts` | The consumer that owns one `WebAgentConnection` per session. |
