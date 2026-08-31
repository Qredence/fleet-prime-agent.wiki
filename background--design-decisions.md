# Design decisions

**Active contributors:** Zachary BENSALEM, Mario Zechner

The decisions behind the current architecture, each with the alternatives that were on the table and the trade-offs accepted. Rationale is mined from `docs/guides/web-interface.md`, `docs/guides/upstream-runtime.md`, `docs/guides/releasing.md`, `web/app/ARCHITECTURE.md`, commit messages, and the code.

## Handler-functions server mounted by client routes

**Decision.** `web/server` exports framework-free `Request → Response` handler functions; `web/app`'s TanStack Start file routes are thin wrappers that mount them (e.g. `web/app/src/routes/api/health.ts` imports `handleHealthGet` from `@prime-agent/web-server` and wires `GET`).

**Alternatives.** A separate Express/Fastify process with its own port; or implementing handlers directly in the app package.

**Trade-offs.** The handlers are host-agnostic: the same functions run under the Vite dev server, under the release launcher's Node `http` server, and in tests, with no second process, no second port, and no proxying. The cost is a boilerplate route file per endpoint plus the discipline that `web/app` never imports `prime-agent` — only the exported handlers.

**Status.** Still believed right. Revisit only if a handler genuinely needs host capabilities TanStack Start cannot express.

## Engine as a pinned tarball, not a vendored fork

**Decision.** The upstream engine is consumed as the stock `prime-agent` release tarball pinned in `PRIME_AGENT_RUNTIME.json` (0.8.1, SHA-256 recorded, served from Qredence's R2 mirror), verified by `scripts/check-prime-agent-runtime.mjs` and, on the release job, downloaded and hash-checked end to end (`PRIME_RUNTIME_VERIFY_TARBALL=1`). Vendoring was abolished deliberately — commit b31d4d8a5 "Replace vendored runtime with stock Prime Agent" ended that era, and `docs/guides/upstream-runtime.md` forbids patching upstream code inside this repository.

**Alternatives.** Vendoring the engine source (the old model); or depending on an npm-published upstream.

**Trade-offs.** Checksum pinning gives byte-exact reproducibility and immunity to upstream registry surprises, at the price of upstream-fix latency: a bug fix ships only when Fleet bumps the pin, and upstream advisories inside the engine's tree (the unfixable extract-zip GHSA-jmr9-qjv8-65gv) cannot be patched from Fleet at all.

**Status.** Still believed right; it is also a hard repo rule (`AGENTS.md`). Revisit the pin cadence if upstream advisories start accumulating faster than releases.

## HTTP-only browser boundary

**Decision.** Browser code (`web/app`, `web/design`) talks HTTP only; `web/server` is the sole package that imports `prime-agent` (see `docs/guides/web-interface.md`).

**Alternatives.** Letting the client import engine types/SDK directly; sharing a monolithic package.

**Trade-offs.** The engine's API surface never crosses into the browser bundle, which keeps the client small and lets the daemon protocol change without touching UI code. The cost is the contract package (`web/protocol`) that must stay in sync with both sides — guarded by rendering-contract checks in `pnpm run check`.

**Status.** Still believed right; the boundary is also enforced by lint rules and repo instructions.

## NDJSON turn stream + SSE replay duality

**Decision.** A turn streams over NDJSON from `POST /api/chat`; out-of-turn pushes and reconnects use `GET /api/chat/events` (SSE) with a `Last-Event-ID` cursor persisted in `sessionStorage`. During an active turn the NDJSON stream is authoritative and the SSE handler skips live frames.

**Alternatives.** One bidirectional WebSocket; SSE only; NDJSON only.

**Trade-offs.** Two channels is more surface than one, but it gives strict request/response semantics for the turn, push semantics for dialogs and state frames, and replay without re-execution. A WebSocket would couple turn lifecycle to connection lifecycle — exactly what page reloads and network blips break.

**Status.** Still believed right. `web/app/ARCHITECTURE.md` documents the exact skip rules; revisit if bidirectional features (beyond dialogs) appear.

## Ring buffer replay instead of re-execution

**Decision.** Each session keeps an in-memory 500-frame ring buffer with monotonic `seq`; reconnecting clients replay everything after their cursor. If the cursor has fallen out of the buffer, the server emits `state.agent_settled` / `resync-required` and the client refetches the session from `/api/chat/session` — it never asks the agent to redo work.

**Alternatives.** Persisting the event log to disk for unbounded replay; re-running the turn from the last checkpoint.

**Trade-offs.** The buffer is cheap and restart-safe enough (events are recoverable from session transcripts), but it explicitly claims no cross-restart durability — `web/docs/architecture/fleet-adapter-contract-v1.md` records that as a v1 decision ("add no misleading cursor guarantee"). Overflow is handled by an explicit resync signal rather than a silent gap.

**Status.** Still believed right. Add persistence only if sessions grow long enough that 500 frames overflows regularly.

## Managed kernels run server-side

**Decision.** The IPython kernel is provisioned by the server (`IpythonKernelProvisioner`) and prewarmed fire-and-forget at session creation; readiness is exposed on `/api/health` and polled every 15 s by the client. First tool use lazily awaits the kernel.

**Alternatives.** Client-launched kernels (Jupyter's classic model); blocking session creation until the kernel is warm.

**Trade-offs.** Blocking would put a ~30 s cold venv boot in front of every new session's UI, so the prewarm is backgrounded and failures surface on first tool use instead. Server-side ownership keeps kernel lifecycle with the process that can also clean it up.

**Status.** Still believed right. One wart — a stale docstring claiming boot-time callers await this and that `/api/chat` 503s — is tracked in [cleanup opportunities](cleanup-opportunities).

## OpenUI schema-generated contract

**Decision.** OpenUI artifacts, plan contracts, and component registries are generated/validated from schemas in `web/protocol` (`openui-*` modules), with contract checks (`check:rendering`: message identities, openui, components, agent-plan contract, registries) wired into `pnpm run check`.

**Alternatives.** Hand-written components per artifact type; free-form HTML rendering.

**Trade-offs.** Generation from schema keeps the UI and the wire format from drifting, at the cost of running the checks on every change. Free-form HTML was rejected outright for security reasons — artifacts render only through the validated, sandboxed path described in [security](security).

**Status.** Still believed right; the checks are the enforcement, so removing them would silently erode the contract.

## Single pnpm lockfile workspace

**Decision.** PR #89 (2026-08-31) unified the repository on one root pnpm workspace (`pnpm-workspace.yaml`, one root `pnpm-lock.yaml`), deleting the root `package-lock.json` (4,137 lines), the web-local lockfile, and the root `.npmrc` (whose `min-release-age=7` became `minimumReleaseAge: 10080`).

**Alternatives.** Keeping the npm-root + web-pnpm split; per-package lockfiles.

**Trade-offs.** One lockfile means one install command, one dependency policy, and one resolution for the engine pin across the launcher and the web server (the runtime check cross-checks the root lockfile). The known scar: a daemon started from a pre-unification install path kept accepting connections but could not spawn workers — now documented as the stale-daemon recovery path in `docs/guides/web-interface.md`.

**Status.** Settled; never run `npm install` at the root.

## Dual CI with CircleCI-only releases

**Decision.** PRs are validated on both GitHub Actions (`ci.yml`, `nightly-sanity.yml`, `changelog-fragment.yml`) and CircleCI (the `ci` workflow, with JUnit results and artifacts); releases run only on CircleCI. The GitHub Actions release workflow (`release-fleet.yml`, 187 lines) was deleted in PR #100.

**Alternatives.** Releases on GitHub Actions; releases on both.

**Trade-offs.** Two CI systems double some compute and require keeping two configs in sync, but CircleCI brought the JUnit result integration and job-level artifacts, and the npm trusted publisher binding is anchored to CircleCI org/project/pipeline-definition IDs — one publish path, one OIDC binding. As a bonus, PR #100 repaired a `config.yml` that did not even compile (misplaced `restore_cache`, invalid `save_cache` key, escaped heredocs).

**Status.** Still believed right while npm trusted publishing is the publish mechanism; revisit if provenance support arrives on either platform (see [release pipeline](deployment--release-pipeline)).

## Version stamped at release time from the tag

**Decision.** `packages/fleet-prime/package.json` carries a placeholder version (`0.1.0`) in git; the CircleCI release job derives the version from the pushed `v*` tag and stamps it with `pnpm version --no-git-tag-version --allow-same-version` before packing.

**Alternatives.** Bumping the version in a release PR (the upstream repo's `prepare v0.5.x` model).

**Trade-offs.** The git tree never carries release versions and re-running a tag reproduces the same stamp; the cost is that the in-repo manifest does not tell you the current release — the tag list does. npm forbids republishing a version, which makes "rebuild the same tag" idempotent for everything except publish.

**Status.** Still believed right for a tag-triggered pipeline.
