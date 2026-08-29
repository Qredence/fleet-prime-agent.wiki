# Patterns and conventions

Active contributors: Zachary BENSALEM, kt, Sebastian Müller

Coding patterns, error handling, and cross-cutting conventions in Fleet Prime Agent. Process rules (branching, PRs, review) live in [Development workflow](how-to-contribute--development-workflow); tooling details in [Tooling](how-to-contribute--tooling).

## Boundaries first

The most important convention is architectural: **`web/server` is the only package that imports `prime-agent`**. Browser code (`web/app/src`, `web/design/src`) talks HTTP and consumes only `@prime-agent/web-protocol` types. If a change needs runtime state in the browser, it goes through a new wire field in the protocol package, a mapper function, and a reducer case, never through an engine import. This rule is what keeps the engine pinnable and swappable; see [Design decisions](background--design-decisions).

Consequences that follow from it:

- Handlers are process-agnostic `Request → Response` functions (`web/server/src/handlers/*.ts`), wrapped by `wrapApiHandler` (`web/server/src/wrap-api-handler.ts`) which catches errors and converts them to `{ message }` JSON responses via `safeErrorMessage`.
- The app's `/api` routes (`web/app/src/routes/api/**`) are one-line shells delegating to those handlers, so the same handlers work behind `VITE_FLEET_PI_CHAT_RUNTIME_URL` against a remote runtime.
- Event mapping is pure: `mapAgentConnectionEvent(state, event) → ChatStreamEvent[]` in `web/server/src/event-mapper.ts` mutates only its own `EventMapperState` and returns frames. That purity is what makes the 50k-line mapper test suite deterministic.

## Singletons survive HMR

Anything long-lived is pinned on `globalThis` so Vite SSR full-module restarts do not destroy it:

- `PrimeBridge` in `web/server/src/singleton.ts` (live sessions, dialog promises, NDJSON listeners).
- `PrimeConfig` in `web/server/src/prime-config.ts` (auth, model registry, per-cwd settings, project registry). The getter also detects pre-upgrade singletons missing newer methods and recreates them.

When adding process-wide state in the server, follow the same pattern: a `get*()` accessor over a `globalThis`-stored instance, plus a `reset*ForTests()` escape hatch.

## TypeScript rules (from `AGENTS.md`)

- No `any` unless absolutely necessary; check `node_modules` for external API type definitions instead of guessing.
- **Never use inline imports.** No `await import("./foo.js")`, no `import("pkg").Type` in type positions, no dynamic imports for types. Always top-level imports.
- Never remove or downgrade code to silence type errors from outdated dependencies; upgrade the dependency instead.
- Never hardcode key checks (e.g. `matchesKey(keyData, "ctrl+x")`). Keybindings are configurable via `DEFAULT_EDITOR_KEYBINDINGS` / `DEFAULT_APP_KEYBINDINGS`-style objects (upstream engine) or preference objects in web-design.
- Comments only when there is serious ambiguity. The codebase keeps a moderate amount of "why" comments on tricky seams (ring buffer, presentation persistence, daemon probing); match that density.
- Do not preserve backward compatibility unless explicitly asked; do not vendor or patch upstream source.

## Formatting and lint

Biome 2.5.5 is the single formatter/linter (`biome.json`): tabs, indent width 3, line width 120. `npm run check` runs `biome check --write --error-on-warnings`, so warnings fail CI. `react-doctor` diagnostics are configured (and selectively waived with dated rationale) in `doctor.config.jsonc`.

## Error handling

- **Wire errors** are structured: `FleetErrorEnvelope` in `web/protocol/src/chat-protocol.ts` carries a `code` (e.g. `AUTH_CREDENTIAL_EXPIRED`, `KERNEL_CRASH`, `CONTEXT_OVERFLOW`, `RATE_LIMIT`), an optional `provider`, `isTerminal`, and a `remediation` (`open_settings_tab`, `restart_kernel`, `retry_turn`, …). The mapper builds these via `createFleetErrorEnvelope` in `web/server/src/event-mapper.ts`; the browser renders actionable remediation buttons instead of raw text.
- **Handler errors** funnel through `wrapApiHandler`; HTTP status codes are reserved for request problems (400 validation, 404 unknown session, 413 oversized attachment, 503 kernel not ready).
- **Dialog timeouts** are data, not exceptions: `PendingDialogRegistry` auto-cancels after 60s and emits a `tool-Question` frame with `state: "output-error"` so every connected UI clears the card.
- Secrets and user content stay out of logs; `PRIME_BRIDGE_DEBUG=1` stderr traces are the only sanctioned debug channel.

## Testing conventions

- Vitest everywhere in the web workspace. Server adapter tests use deterministic doubles: `web/server/src/connection-runtime.ts` wraps a real `AgentSession` in a no-op `AgentSessionRuntime`, and `setBridgeForTests`/`resetBridgeForTests` swap the singleton. No real provider APIs, keys, or paid tokens in tests (`AGENTS.md`).
- Contract tests guard the seams: `web/server/src/__tests__/fleet-contract.test.ts` (protocol), `event-mapper.test.ts` (mapping ledger), `prime-bridge.test.ts` (bridge behavior), `daemon-runtime.test.ts` (daemon lifecycle), `web/app` reducer and hook tests (`chat-stream-state.test.ts`, `use-pi-chat-messaging.test.tsx`, …).
- Rendering contracts are checked without a browser: `web/design/scripts/message-turn-identity-check.tsx`, `openui-render-check.tsx`, `component-contract-check.ts`, `agent-plan-contract-check.ts` (run by `npm run check:rendering`).
- Playwright smoke e2e lives in `web/app/playwright/` (`smoke.spec.ts`, `workspace-file-tree.spec.ts`).
- If you create or modify a test file, run it from the package root and iterate until green: `cd web/server && pnpm exec vitest run src/__tests__/<file>`.

## Dependency policy

- `.npmrc` sets `min-release-age=7`; dependabot (`/.github/dependabot.yml`) uses a matching cooldown. Engine-managed dependencies are excluded from dependabot scope. Never bypass the age gate for routine updates; urgent security patches use `npm install --min-release-age=0 <pkg>` explicitly.
- The engine tarballs are pinned by URL + SHA-256 in `PRIME_AGENT_RUNTIME.json` and mirrored into `package-lock.json` / `web/pnpm-lock.yaml`; `scripts/check-prime-agent-runtime.mjs` keeps them in lockstep.
- Root uses npm; `web/` uses pnpm 11 with settings in `web/pnpm-workspace.yaml` (not `.npmrc`).

## Upstream runtime upgrades

Engine behavior (providers, models, daemon protocol, CLI) changes upstream. A pin upgrade is: update `PRIME_AGENT_RUNTIME.json` and the matching dependency URLs, `npm install` + `pnpm --dir web install`, then `node scripts/check-prime-agent-runtime.mjs`, web typechecks, and the adapter parity tests. Review `web/docs/architecture/fleet-adapter-contract-v1.md` against any daemon protocol or schema revision change before merging. Do not patch upstream code in this repo.

## Commit and PR conventions

- Conventional-commit-style prefixes in recent history: `fix(web):`, `feat(web-server):`, `chore(deps):`, `ci(circleci):`; `codex:` prefix for agent review-fix commits.
- Changelog fragments: the `changelog-fragment.yml` CI gate requires a fragment for changed packages or a `no-changelog` label. Do not add changelogs into copied upstream directories.
- Issue/PR comments: written via temp files (`gh ... --body-file`), one final comment, concise and technical.
- Closing issues via commit: include `fixes #<number>` / `closes #<number>`.
