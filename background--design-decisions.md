# Design decisions

Active contributors: Zachary BENSALEM, Sebastian Müller, Seth Karten, kt

The why-history of the repository, from the de-vendor migration onward.
Working plans referenced here live in `plans/` (gitignored); the adapter
contract lives in `web/docs/architecture/fleet-adapter-contract-v1.md`.

## 1. De-vendor: stop merging the engine, start pinning it

Decision recorded in `plans/015-devendor-fleet-prime-web.md` (status:
APPROVED), executed on 2026-08-27 in commit `b31d4d8a5`.

**The problem.** While the engine was vendored under `packages/` and
`prime-agent-runtime/`, every upstream upgrade cost a full merge. The last
such merge before the decision: 37 conflicts across 145 fork commits and 138
modified runtime files since the merge-base. Vendoring also meant the fork's
dependency surface and the upstream surface drifted continuously.

**Ground truths that shaped the decision** (verified in the plan):

- There is no npm package to install. `@earendil-works/pi-coding-agent` on
  npm is a different lineage (Mario Zechner's original pi project);
  `@primeintellect/prime-agent` is a 404.
- Upstream distributes through R2 tarballs with SHA-256-verified releases, so
  a tarball dependency is the only real option and Qredence mirrors pinned
  tarballs into its own R2 bucket.
- `web/server` was already dependency-clean: it imported only public API
  symbols and zero fork-only members, and all of them existed in upstream
  0.8.0. This was the key enabler.

**Workstreams.** WS1 upstreamed security hardening and small fixes; WS2 added
a web purity gate; WS3 built the `packages/fleet-prime` wrapper package and
redesigned distribution (web bundle + launcher from R2, runtime tarball
pinned); WS4 defined the supply-chain policy (exact pin + SHA-256, no
floating latest, previous release kept downloadable for rollback); WS5
deleted the vendored trees; WS6 folded parity testing into the web test
suites.

**The result.** The vendored packages (`packages/coding-agent` at 892 files,
`packages/ai` at 142, `packages/tui` at 75, `packages/agent`, and
`prime-agent-runtime/`) were deleted, roughly 376k lines. What replaced them
is `PRIME_AGENT_RUNTIME.json` plus one thin launcher package and three pinned
tarball dependencies. An upgrade is now a manifest bump with lockfile
verification and parity tests, not a merge. Leftover debris from the vendored
era is catalogued in [Cleanup opportunities](cleanup-opportunities).

## 2. Web purity: one adapter layer

The browser never imports `prime-agent`. `web/app` (TanStack Start) and
`web/design` (components) talk HTTP only; `web/server` is the single adapter
layer allowed to import the runtime, and the wire contract is a separate
package, `web/protocol`. This rule is in `AGENTS.md` and enforced socially
plus through the purity gate direction in plan 015 (WS2): `web/server` may
only use symbols present in the installed runtime's public `.d.ts`, which is
what made the de-vendor possible in the first place. The boundary section of
the adapter contract states that no `web/app` or `web/design` component may
import runtime classes or infer execution state from raw internal text.

## 3. NDJSON + SSE instead of a WebSocket

The transport split (documented in `web/app/ARCHITECTURE.md`):

- `POST /api/chat` streams exactly one turn as NDJSON `ChatStreamEvent`
  frames. The NDJSON stream is authoritative while a turn is active; the SSE
  handler skips frames during streaming.
- `GET /api/chat/events` is an SSE channel for out-of-turn pushes (dialog
  questions, status notifications), with replay from a per-session ring
  buffer of 500 seq-numbered frames. Clients reconnect with `Last-Event-ID`
  and replay resumes strictly after that seq; overflow emits
  `state: resync-required` and the client rehydrates from
  `GET /api/chat/session`.

The rationale visible in the design: unidirectional server-to-browser push
fits SSE natively, plain `fetch` streaming keeps the turn path free of
connection-lifecycle coupling, and sequence numbers plus a bounded replay
buffer give reconnect safety without persistent cursors. The adapter contract
explicitly keeps the NDJSON turn stream without a durable sequence envelope
and defers a unified event ID/cursor until the server can honor it across all
paths. Handlers are process-agnostic `Request → Response` functions, which is
also why they mount as thin wrappers in TanStack Start routes and remain
testable without a server.

## 4. globalThis singletons to survive Vite HMR

`PrimeBridge` (`web/server/src/singleton.ts`) and the `PrimeConfig` singletons
(`web/server/src/prime-config.ts`) are pinned on `globalThis`. Vite's SSR
full-module restarts on any HMR would otherwise wipe live sessions, open
dialog promises, ring buffers, and cached auth/model state mid-request. In
production the module never reloads, so the pin is a no-op there. The config
singleton additionally self-heals: a pre-upgrade singleton missing newer
methods (e.g. `setDefaultCwd` or `projectRegistry`) is replaced and the
workspace root is re-resolved.

## 5. Capability negotiation and reasoning privacy

Optional adapter features are negotiated instead of assumed. The `start`
frame of `POST /api/chat` and the `connected` frame of the SSE channel carry
`adapterCapabilities` (`{ protocolVersion, schemaRevision, features[] }`);
the field is simply absent for older adapters, and a missing or malformed
capability disables only the corresponding enhancement. The first and so far
only capability is `reasoning-summary-v1`: raw `thinking_delta` events are
suppressed server-side, and only a controlled reasoning presentation with a
fixed phase vocabulary is forwarded, through live frames, transcript
messages, cold hydration, copy, and export. The decision came from a privacy
audit in the adapter contract (the "v1 safety invariant": raw detailed
reasoning must not be emitted, stored, promoted, copied, exported, or
rendered by default). Future capabilities (`tool-metadata-v1`,
`parallel-tool-groups-v1`, etc.) follow the same gate: explicit stable IDs
from bridge or runtime, never inference from timestamps or indentation.

## 6. Fleet and prime-agent coexistence

The installer installs `fleet-agent` as its own shim in `~/.local/bin` and
never touches an existing `prime-agent` binary: it detects one on PATH,
prints its location, and leaves it alone. Both products share
`~/.prime/agent/` state (sessions, settings, auth, kernel venv, logs), which
is intentional: a session created in the TUI is resumable in Fleet and vice
versa. The installer smoke test plants a sentinel `prime-agent` and fails if
it is modified. `fleet-agent agent <args>` forwards to the pinned stock CLI
for users who want the TUI from the same installation.

## 7. The AgentConnection seam (historical ADR)

`docs/adr/0001-kill-interactivemode-localsessionhost.md` predates the
de-vendor and documents removing `InteractiveModeLocalSessionHost`, a
"legacy" backdoor that exposed raw `AgentSession`, `SessionManager`, and
`ExtensionRunner` to terminal UI code. Every feature built on it silently
became daemon-incompatible. The ADR widened `AgentConnection` instead: an
`extensions` sub-interface, a read-only `SessionView`, and an `afterReplace`
hook with a narrow `ReplacedClientContext`. Executable callbacks stay
permanently process-local; daemon adapters throw
`AgentConnectionUnsupportedError` for them.

Kept as historical context because Fleet's web adapter sits on exactly this
seam: `web/server` drives sessions through `DaemonAgentConnection` /
`AgentConnection` only, never through process-local members. `CONTEXT.md` is
the language guide for the seam's vocabulary (AgentConnection, SessionView,
afterReplace, seedMessages, extensions) and its anti-terms.

## 8. min-release-age dependency policy

`.npmrc` sets `min-release-age=7`, so npm never resolves package versions
published less than a week ago; `.github/dependabot.yml` applies the same
7-day `cooldown` to automated update PRs. The policy is a supply-chain
circuit breaker: a compromised or broken release has a week to be noticed
before it can enter a fresh install. Two carve-outs: security-advisory PRs
are exempt from cooldown, and urgent patches can override locally with
`npm install --min-release-age=0 <pkg>`. Enforcement requires npm >= 11.10
(older npm ignores the setting). Engine-managed dependencies are ignored by
dependabot at the root because they belong to the pinned runtime, not to this
repo.

## Related

- [Background overview](background)
- [Cleanup opportunities](cleanup-opportunities)
- [Deployment](deployment) — runtime pin distribution
- [Patterns and conventions](how-to-contribute--patterns-and-conventions)
