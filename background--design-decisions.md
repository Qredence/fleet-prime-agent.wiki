# Background — design decisions

Active contributors: Mario Zechner, Zachary BENSALEM, kt

The six decisions that shape Fleet Prime Agent. Each section states the
decision, the rationale, the enforcement mechanisms, and where to verify.

## 1. Verbatim vendoring of the upstream engine

**Decision.** The engine (`packages/ai`, `packages/agent`, `packages/tui`,
`packages/coding-agent`, `prime-agent-runtime/`) is a byte-for-byte copy of
upstream `PrimeIntellect-ai/prime-agent` pinned by the root `UPSTREAM`
manifest (currently `v0.8.0`, sha `8d7deeab5861bf9d77bde3d8511046a5c799818d`,
per `UPSTREAM`). All fleet code lives in `web/`, `scripts/`, and root files.
Local edits to vendored paths are forbidden outright (`AGENTS.md`: "Never edit
anything under `packages/` or `prime-agent-runtime/`").

**Rationale.** Fleet gets engine stability without maintaining a fork's merge
burden, and upstream keeps its velocity: features are developed in upstream's
repo and consumed here through a tagged release. Because the copy is verbatim,
drift is detectable mechanically rather than by review.

**Mechanisms.**

- `node scripts/sync-upstream.mjs --verify` (wired as `npm run check:upstream`)
  fails `npm run check` if vendored dirs differ from the pinned tag; it is the
  first step of CI checks.
- `.github/workflows/upstream-sync.yml` runs nightly (cron `17 4 * * *`) and
  opens a sync PR automatically when upstream moves.
- `node scripts/sync-upstream.mjs --report <tag>` previews a sync, including
  changes to the adapter-consumed exports (`createAgentSession`,
  `AgentSessionEvent`, `ExtensionUIContext`, `IpythonKernelProvisioner`,
  `SessionManager`) and daemon protocol constants.
- Emergency engine patches require a dedicated branch and are treated as
  temporary exceptions until upstream ships an equivalent fix (`AGENTS.md`).

**Companion rule.** When a sync touches the public surface the adapter
consumes, `web/server` must be updated in the same PR — see
`web/docs/architecture/fleet-adapter-contract-v1.md`. Engine changes belong
upstream; web-specific exports must never be added to `packages/coding-agent`.

## 2. The connection-seam architecture (ADR 0001)

**Decision.** `AgentConnection` is the single client-side seam between any
front end (terminal, RPC, web) and the agent runtime. Every documented way of
reaching around it has been deleted or narrowed.

**Rationale and history.** `docs/adr/0001-kill-interactivemode-localsessionhost.md`
records the removal of `InteractiveModeLocalSessionHost`, a "legacy" backdoor
that exposed raw `AgentSession`, `SessionManager`, and `ExtensionRunner` plus
`runtimeHost.session.agent.signal` to terminal UI code whenever the connection
was in-process. Consequence: every feature built through the host silently
became daemon-incompatible, and the connection contract was undercut from the
inside. "Document-only" mitigation had already failed once ("it had already
produced many call sites in one file"), so the host was deleted entirely.

**What replaced raw access** (all per ADR 0001):

- An `extensions` sub-interface on `AgentConnection` (completions, diagnostics,
  shortcuts, message/tool renderers, `bindExtensions`).
- `SessionView`, a read-only serializable projection of `AgentSession`.
- An `afterReplace` hook with a narrow `ReplacedClientContext`
  (`sendUserMessage` / `notify` / `setEditorText`), replacing the old
  `withSession`/`setup` hooks for portable clients.
- `seedMessages` on `new_session`, wire-supported at `DAEMON_PROTOCOL_VERSION` 8.

**Language discipline.** `CONTEXT.md` makes the boundary a vocabulary matter,
not just a type-checking one. It defines the seam terms (`AgentConnection`,
`extensions`, `SessionView`, `ReplacedClientContext`, `afterReplace`,
`seedMessages`) and lists anti-terms to avoid (`host`, `bridge` except
historical, `withSession`, `setup`). `InteractiveModeLocalSessionHost` itself
is listed under "Anti-terms (removed from the language)".

**Hard limits.** Executable callbacks cannot cross a socket, so the extension
surface, `getAbortSignal`, `getReadonlySessionManager`, `getSystemPromptSync`,
and `setup`/`withSession` stay permanently process-local: daemon adapters
throw `AgentConnectionUnsupportedError`. Rejected alternatives recorded in the
ADR: keeping the host as "in-process only" (documentation had not worked), and
inventing wire shapes for executable callbacks (a different product contract).
`interactive-mode-boundary.test.ts` asserts behavior, not just imports.

## 3. Dual package-manager split (npm root, pnpm web)

**Decision.** The npm workspace at the repo root owns `packages/*`; a separate
pnpm workspace under `web/pnpm-workspace.yaml` owns `app`, `design`,
`protocol`, `server`, `video`. Install order is fixed: `npm install` at the
root, then `pnpm install --dir web`.

**Rationale.** The two trees have different dependency policies (the web stack
is Qredence product code; the engine is upstream-owned), and mixing them would
let either package manager rewrite the other's layout.

**Link strategy.** `web/server/package.json` depends on
`@earendil-works/pi-agent-core`, `@earendil-works/pi-ai`, and
`@earendil-works/pi-coding-agent` via pnpm `link:` (not `file:`) pointing into
`packages/`, so nested agent dependencies resolve through the root npm tree
rather than a copied subtree. `web/pnpm-workspace.yaml` adds matching
`overrides` for all four `@earendil-works/*` packages and explicitly excludes
`packages/{ai,agent,tui,coding-agent}` from the pnpm `packages:` list for the
same reason.

**Known footgun.** Running pnpm at the repo root rewrites the root
`node_modules` to a pnpm layout, replaces the npm workspace links for
`@earendil-works/*` with registry-published builds, and drops a stray
`pnpm-workspace.yaml` (placeholder `allowBuilds`) and `pnpm-lock.yaml` at the
root. Recovery: delete those two files and re-run `npm install` at the root;
never commit them (`AGENTS.md`). Related hygiene rules: never `npm install`
inside `web/`, never `pnpm install` at the root.

**Supply-chain alignment.** Both managers enforce a 7-day release cooldown:
`.npmrc` sets `min-release-age=7` (requires npm >= 11.10) and
`web/pnpm-workspace.yaml` sets `minimumReleaseAge: 10080` minutes, plus a
`trustPolicy: no-downgrade` with two documented exclusions
(`@pierre/theme@2.0.0`, `semver@6.3.1`).

## 4. In-process bridge over daemon attach for web

**Decision.** `web/server` attaches sessions in-process via
`createAgentSessionFromServices` behind an HTTP adapter (`prime-bridge.ts`,
handlers); it does not connect to the daemon. Documented as a deliberate gap
in `web/app/ARCHITECTURE.md`: "No daemon-backed attach (`AgentConnection`).
Web uses in-process `createAgentSession` via the HTTP adapter."

**Rationale.** For a localhost-bound single-user product, in-process attachment
avoids a socket hop and keeps `web/server` free of daemon wire-revision
constraints. The adapter contract notes this explicitly: "Sessions attach
in-process (`createAgentSessionFromServices`), so daemon wire revisions do not
constrain `web/server`."

**Costs and boundaries.** The browser still talks only HTTP (NDJSON + SSE);
no `@earendil-works/*` import may appear in `web/app/src` or `web/design`.
`web/server` owns all Prime Agent imports, session attachment, event mapping,
pending dialogs, and replay buffers (`fleet-adapter-contract-v1.md`,
"Boundary"). Remaining gaps from `web/app/ARCHITECTURE.md`: pending dialogs
are not persisted across server restart, and there is no multi-user auth (the
server binds to `127.0.0.1` with no tokens). If a daemon-backed attach lands
later, it plugs into the same `AgentConnection` seam from decision 2.

## 5. NDJSON + SSE double-channel streaming

**Decision.** Two channels, two jobs. The turn stream over `POST /api/chat`
is NDJSON and stays authoritative during an active turn. A separate SSE
channel handles out-of-turn pushes and reconnect-time replay.

**Evidence.** `web/app/ARCHITECTURE.md` ("Client SSE flow"): `usePiChat`
opens one `EventSource` per in-flight `sessionId`; during streaming/submitted
states the SSE handler skips frames the NDJSON stream already delivered, while
out-of-turn pushes (`tool-Question` requests, `state` frames for
`notify`/`setStatus`, `ipython_sent_agent_message`) apply to the same reducer.
On reconnect, the client resumes the SSE cursor without a server round-trip;
session reload combines `chatClient.resumeSession` (history fetch) with SSE
replay of frames emitted while the tab was closed.

**Ordering guarantee.** Per `fleet-adapter-contract-v1.md`: every dispatched
frame lands in a per-session in-memory ring buffer (`web/server/src/ring-buffer.ts`)
with monotonically increasing integer `seq`; SSE clients reconnect with
`Last-Event-ID` and receive frames strictly greater than that value. On
overflow the server emits `state.agent_settled` with `resync-required` and the
client rehydrates. The contract deliberately claims no cross-restart cursor
durability — that is deferred to a future `recovery-cursor-v1` capability.

**Why not one channel.** A single request-scoped stream cannot carry events
that occur outside a turn (approval dialogs, status pushes), and a single
socket would couple turn lifetime to connection lifetime. The split keeps the
authoritative turn data simple while giving reconnects a durable-enough replay
path.

## 6. Tool cards as typed frames (event-mapper purity)

**Decision.** The browser never interprets raw runtime events or internal
text. `web/server/src/event-mapper.ts` translates upstream session events into
typed `ChatStreamEvent` frames from `web/protocol/src/chat-protocol.ts`
(`delta`, `tool`, `state`, `reasoning`, ...), and every tool card gets a
normalized typed name (`tool-Bash`, `tool-IPython`, ...) via explicit mapping.

**Purity rules.** `event-mapper.ts` imports only types from
`@earendil-works/*` packages plus protocol contracts — no runtime behavior
crosses the boundary. Unknown upstream session events are silently ignored by
the mapper with a compile-time exhaustiveness tripwire, so an upstream sync
that adds events surfaces as a compile error in `web/server` rather than
malformed frames reaching the browser.

**Privacy consequence.** The strongest example of the pattern is
`reasoning-summary-v1`: the mapper suppresses raw `thinking_delta` text from
live frames, final messages, cold hydration, copy, and export, replacing it
with small controlled `reasoning` presentations derived from lifecycle events.
The contract states the invariant directly: "Raw detailed reasoning must not
be emitted in the standard browser event stream, stored in standard message
parts, promoted to assistant text, copied, exported, or rendered by default"
(`fleet-adapter-contract-v1.md`).

**Extension path.** New presentation features arrive as capability-gated,
optional frames (`adapterCapabilities` advertised in the `start` frame of
`POST /api/chat` and re-advertised in the SSE `connected` frame), with defined
fallbacks when a capability is absent — future `tool-metadata-v1`,
`parallel-tool-groups-v1`, and `queue-presentation-v1` follow this route.
Component readiness gates in the contract block UI features until real
semantics exist (for example, parallel groups must come from an explicit
group ID, "never timestamp inference").
