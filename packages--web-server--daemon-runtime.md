# Daemon runtime

Active contributors: Zachary BENSALEM

`web/server/src/daemon-runtime.ts` (415 lines) is the production connection
layer of the [web server](packages--web-server). It makes sure the shared Prime Agent
daemon is running, verifies its protocol identity against the pinned runtime,
creates resident daemon sessions, and wraps them in a reconfigurable
`AgentConnection` the [PrimeBridge](packages--web-server--prime-bridge) can treat as stable.
It also owns session-store path resolution and session listing.

Production always uses the daemon. The in-process adapter
(`web/server/src/in-process-test-connection.ts`) exists only as an explicit
test factory, and `web/server/src/connection-runtime.ts` provides a test shim
that wraps a live `AgentSession` in a minimal `AgentSessionRuntime`.

## Purpose

- Probe and, when needed, spawn the pinned `prime-agent` CLI in daemon mode
  on the default unix socket.
- Reject daemons whose protocol identity does not match the pinned runtime.
- Create/attach daemon-backed connections (`DaemonAgentConnection`) with
  daemon recovery support.
- Resolve the same session directory the CLI uses so Fleet and the CLI agree
  on the session store.

## Key abstractions

| Name | File path | Description |
| --- | --- | --- |
| `ensureFleetDaemonRunning` | `web/server/src/daemon-runtime.ts` | Idempotent daemon startup per socket path; failed attempts are retryable |
| `probeDaemon` / `matchesPinnedDaemon` | `web/server/src/daemon-runtime.ts` | Connect + hello check against `DAEMON_PROTOCOL_NAME@VERSION` |
| `connectFleetDaemon` | `web/server/src/daemon-runtime.ts` | Ensures the daemon, then returns a verified `DaemonClient` |
| `openDaemonConnection` | `web/server/src/daemon-runtime.ts` | `create` request with a `resident` lifecycle, then `DaemonAgentConnection.attach` |
| `createReconfigurableConnection` | `web/server/src/daemon-runtime.ts` | `Proxy` over the connection that can reopen the session with a new `appendSystemPrompt` |
| `createDaemonWebAgentConnection` | `web/server/src/daemon-runtime.ts` | The production `WebAgentConnectionFactory` consumed by the bridge |
| `listDaemonSessions` | `web/server/src/daemon-runtime.ts` | `list` request returning `SessionSummary[]` for the configured store |
| `sessionDirectoryForCwd` | `web/server/src/daemon-runtime.ts` | Effective session store: env override, settings `getSessionDir()`, or `<agentDir>/sessions` |
| `runtimeHostFor` | `web/server/src/connection-runtime.ts` | Test shim wrapping an `AgentSession` in a no-op `AgentSessionRuntime` |
| `createInProcessTestAgentConnection` | `web/server/src/in-process-test-connection.ts` | Test-only factory building an `InProcessAgentConnection` |

## Daemon probing and spawning

The daemon listens on `defaultDaemonSocketPath()` (a unix socket under the
user's home). Startup is single-flight per socket: `ensureFleetDaemonRunning`
stores the in-flight promise in `daemonStartupPromises` and removes it in
`finally`, so concurrent callers share one attempt and a failure is retryable.

`probeDaemon` opens a `DaemonClient`, waits for the hello with a 1s timeout,
and classifies the result:

- `compatible` — hello protocol name and version exactly match the pinned
  runtime's `DAEMON_PROTOCOL_NAME` and `DAEMON_PROTOCOL_VERSION`.
- `incompatible` — a daemon answered but with a different identity. Fleet
  refuses to use it and never spawns over it; the error tells the user to
  stop that daemon or pick another socket path.
- `unreachable` — nothing listening (or hello timed out).

If the initial probe is `unreachable`, `startDaemon` spawns
`process.execPath <resolved prime-agent entry>/../bundle/cli.js --mode daemon
--daemon-socket <socket>` detached with stdio ignored, then polls the probe
every 50ms against a 30s deadline. A non-pinned daemon claiming the socket
during that window aborts startup with the incompatibility error.

The CLI entrypoint is resolved from the installed `prime-agent` package via
`import.meta.resolve`, so the spawned daemon always matches the pinned
runtime tarball, never a user PATH copy.

```mermaid
graph TD
    A[createDaemonWebAgentConnection] --> B[connectFleetDaemon]
    B --> C{probeDaemon}
    C -->|compatible| D[verified DaemonClient]
    C -->|unreachable| E[spawn pinned CLI --mode daemon]
    E -->|poll every 50ms, 30s deadline| C
    C -->|incompatible| F[refuse: non-pinned daemon]
    D --> G[create resident session]
    G --> H[DaemonAgentConnection.attach]
    H --> I[reconfigurable Proxy]
    I --> J[WebAgentConnection to PrimeBridge]
    G -.->|recoverDaemon| B
```

## Session creation and attach

`openDaemonConnection` sends a `create` request:

```json
{
  "type": "create",
  "sessionPath": "<optional, for resume>",
  "config": {
    "cwd": "...",
    "agentDir": "...",
    "sessionDir": "...",
    "telemetryDisabled": true,
    "thinking": "<optional>",
    "appendSystemPrompt": ["<OpenUI prompt when enabled>"]
  },
  "lifecycle": "resident"
}
```

On success it calls `DaemonAgentConnection.attach(client, activeSessionId, ...)`
with:

- `closeClientOnDispose: true` — the per-connection client is owned by the
  bridge session.
- `recoverDaemon: () => ensureFleetDaemonRunning(cwd, socketPath)` — the
  connection can resurrect the daemon after a crash and reattach.
- `sendClientEnv: false` — the worker never receives the server process env.
- `supportsExtensionUi: true` — daemon extensions may send serialized
  `extension_ui_request` events, which the bridge routes through its dialog
  registry.

`runtimeConfig` builds the worker config. The OpenUI prompt, when enabled,
enters through `appendSystemPrompt` because the daemon protocol fixes the
system prompt at worker creation.

## Reconfigurable connection wrapper

Fleet toggles the OpenUI prompt per request, but `appendSystemPrompt` is
immutable once a daemon worker exists. `createReconfigurableConnection`
solves this by reopening the same persisted session between turns:

- A `Proxy` intercepts every access. `subscribe` and
  `onBeforeSessionInvalidate` are recorded so they can be reattached after a
  reopen; `dispose` marks the wrapper disposed and awaits any in-flight
  reconfiguration; everything else forwards to the current connection.
- `setOpenUIPrompt(state)` schedules `scheduleReconfiguration`, chained per
  session: `waitForIdle`, dispose the current connection, `kill` the daemon
  worker, `openDaemonConnection` again with the stored `sessionPath` and the
  new prompt, then `resubscribe` all bridge listeners.
- `terminate()` kills the daemon worker (used before deleting a session
  file); `deleteSessionFile(path)` sends `delete_saved_session` through a
  fresh client, which lets session deletion work without an active attach.

The bridge consumes the returned `WebAgentConnection`
(`{connection, openUIPrompt, setOpenUIPrompt, terminate, deleteSessionFile}`)
and treats `connection` as the only runtime entry point.

## Session directory resolution

`sessionDirectoryForCwd(cwd)` mirrors the CLI's store selection:

1. `PRIME_AGENT_SESSION_DIR` or `PRIME_AGENT_CODING_AGENT_SESSION_DIR` env
   (tilde-expanded, resolved against the cwd).
2. The cwd-scoped `SettingsManager.getSessionDir()` from
   [prime-config](packages--web-server).
3. `<agentDir>/sessions` (agentDir is `getAgentDir()`, typically
   `~/.prime/agent`).

Returning an explicit default prevents a daemon first started with a one-off
`--session-dir` from making a private directory visible to Fleet.
`resumeSessionByPath` in the bridge uses this to reject transcripts outside
the configured store.

`listDaemonSessions(cwd?)` opens a verified client and issues a `list`
request with `all: true` and the resolved `sessionDir`, validating every row
as a `SessionSummary` (`id`, `sessionId`, `cwd` strings).

## Test shims

Production never constructs these; they exist so bridge and mapper tests run
without a daemon or provider calls:

- `web/server/src/in-process-test-connection.ts` —
  `createInProcessTestAgentConnection` builds a real `AgentSession` via
  `createAgentSessionRuntime` + `createAgentSessionServices`, wraps it in
  `InProcessAgentConnection`, and exposes `bindUiContext`
  (`bindHeadlessExtensions`), an in-place `setOpenUIPrompt` (mutates the
  session's `appendSystemPrompt`), and `deleteSessionFile`.
- `web/server/src/connection-runtime.ts` — `runtimeHostFor(session)` builds a
  minimal `AgentSessionRuntime` (`session`, no-op rebind/invalidate hooks,
  `dispose` → `session.disposeAsync`) so tests can drive the connection seam
  directly.

## Integration points

- [PrimeBridge](packages--web-server--prime-bridge) injects `createDaemonWebAgentConnection` as
  the default `connectionFactory` and `listDaemonSessions` as the default
  `sessionLister`; both are replaceable through `PrimeBridgeOptions`.
- [prime-config](packages--web-server) supplies `agentDir`, cwd-scoped settings, and the
  default cwd.
- The daemon wire protocol is upstream-owned; see
  [daemon protocol](api--daemon-protocol) for the compatibility
  rules and the parity-test requirement on upgrades.

## Entry points for modification

- New daemon request type (beyond `create`/`list`/`kill`/
  `delete_saved_session`): extend the call sites here, not in the bridge.
- Socket path policy: `connectFleetDaemon` currently pins
  `defaultDaemonSocketPath()`; any change must keep the protocol identity
  check.
- Startup timing: `DAEMON_STARTUP_TIMEOUT_MS` (30s),
  `DAEMON_PROBE_TIMEOUT_MS` (1s), `DAEMON_POLL_DELAY_MS` (50ms).

## Key source files

| File | Notes |
| --- | --- |
| `web/server/src/daemon-runtime.ts` | Probe/spawn/attach/reconfigure/listing |
| `web/server/src/connection-runtime.ts` | `runtimeHostFor` test shim |
| `web/server/src/in-process-test-connection.ts` | Explicit in-process test adapter |
| `web/server/src/__tests__/daemon-runtime.test.ts` | Session-dir resolution parity suite |

Back to [web server](packages--web-server).
