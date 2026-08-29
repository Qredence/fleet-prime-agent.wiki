# Testing

Active contributors: Mario Zechner, kt, Zachary BENSALEM, Armin Ronacher

What tests exist, how they run, and the rules that keep them deterministic. Verification commands that ship with `npm run check` are covered in [Development workflow](how-to-contribute--development-workflow); architecture-level conventions in [Patterns and conventions](how-to-contribute--patterns-and-conventions).

## Frameworks

- **Vitest 4** everywhere in the `web/` workspace. `web/server` runs in a `node` environment (`web/server/vitest.config.ts`, includes `src/**/*.{test,spec}.ts`). `web/app` runs in `happy-dom` with `@vitejs/plugin-react`, tsconfig path aliases, and v8 coverage (`web/app/vitest.config.ts`, includes `.ts` and `.tsx`).
- **Playwright** for e2e smoke in `web/app/playwright/` (`web/app/playwright.config.ts`): a single Chromium project, `workers: 1`, `fullyParallel: false`, base URL `http://127.0.0.1:3000` (override with `PLAYWRIGHT_BASE_URL`), 2 retries and `forbidOnly` in CI. The `webServer` block boots `pnpm run dev` if nothing is listening, and reuses an existing dev server outside CI.

## Inventory

### `web/server` — 25 files in `web/server/src/__tests__/`

The adapter test bed. Highlights:

| File | What it covers |
| --- | --- |
| `event-mapper.test.ts` | The adapter parity suite: ~53k characters mapping upstream `AgentConnectionEvent` / `AgentSessionEvent` streams to `ChatStreamEvent` frames, including the controlled `reasoning-summary-v1` behavior and cold-hydration regressions. This is the ledger behind `web/docs/architecture/fleet-adapter-contract-v1.md`. |
| `prime-bridge.test.ts` | Bridge lifecycle: session create/resume/switch, dispatch to listeners and ring buffers, `PRIME_BRIDGE_DEBUG` traces, kernel gate state. |
| `daemon-runtime.test.ts` | Daemon probing and startup: protocol identity matching (`DAEMON_PROTOCOL_NAME@VERSION`), incompatible-daemon rejection, socket lease behavior. |
| `fleet-contract.test.ts` | Wire contract: `FleetErrorEnvelope` codes, attachment limits from `web/protocol/src/fleet-contract.ts`. |
| Handler tests | `chat.test.ts`, `chat-start-id.test.ts`, `chat-attachments-handler.test.ts`, `chat-providers*.test.ts`, `chat-settings-handler.test.ts`, `chat-models-discover.test.ts`, `workspace-*.test.ts` (browse, file, root, tree), `session-list-handlers.test.ts`. |
| Support tests | `sse-replay.test.ts` (ring buffer overflow → `resync-required`), `pending-dialogs.test.ts` (60s dialog timeout), `openui-artifact.test.ts` (sanitizer + CSP), `managed-attachments.test.ts`, `project-registry.test.ts`, `custom-provider-store.test.ts`, `session-manager.test.ts`, `prime-config.test.ts`. |

### `web/app` — 20 files in `web/app/src/lib/pi/`

Browser-side state and hooks: `chat-stream-state.test.ts` (the NDJSON reducer, including capability fallback and terminal sanitization), `use-pi-chat-messaging.test.tsx`, `use-chat-view.test.ts`, `slash-commands.test.ts`, `plan-parser.test.ts` / `plan-state.test.ts` / `plan-presentation.test.ts`, `chat-queries.test.tsx`, `chat-helpers.test.ts`, `chat-runtime-url.test.ts`, `pending-attachment-lifecycle.test.ts`, `prime-agent-artifacts.test.ts`, `session-sidebar.test.tsx` / `session-sidebar-model.test.ts`, `workspace-panel.test.tsx`, `workspace-suggestions.test.ts`, `beui-tool-normalizer.test.ts`, `session-insights-panel.test.tsx`, plus regression suites (`react-doctor-regressions.test.tsx`, `review-regressions.test.tsx`).

### `web/design` — contract checks without a browser

`web/design/scripts/` holds render-contract checks driven by `tsx` and `happy-dom` (no Playwright). They run via the design package's `check:*` scripts and are part of `npm run check:rendering` at the root:

| Script | Package script |
| --- | --- |
| `message-turn-identity-check.tsx` | `check:message-identities` |
| `openui-render-check.tsx` (+ `generate-openui-contract.ts`) | `check:openui` |
| `component-contract-check.ts` | `check:components` |
| `agent-plan-contract-check.ts` | `check:agent-plan-contract` |

`check:rendering` at the root runs `check:message-identities` and `check:openui`; the workspace script `check:rendering` in `web/package.json` additionally runs `check:components` and `check:agent-plan-contract`.

### e2e smoke

- `web/app/playwright/smoke.spec.ts` — chat shell boots, composer accepts input, submitting a message fires `POST /api/chat` or degrades to an error toast when CI has no kernel.
- `web/app/playwright/workspace-file-tree.spec.ts` — workspace file tree rendering.

These are not part of `npm run check` or CI's default gate; run them locally with `pnpm --dir web --filter @prime-agent/web exec playwright test` or `cd web/app && pnpm exec playwright test` (`test:e2e` script).

## Test doubles: no real providers

`AGENTS.md` requires the web server's deterministic test doubles for adapter tests: never real provider APIs, real API keys, or paid tokens.

- `web/server/src/connection-runtime.ts` — `runtimeHostFor(session)` wraps a real `AgentSession` in a no-op `AgentSessionRuntime`, so `InProcessAgentConnection` can be exercised without the runtime factory.
- `web/server/src/in-process-test-connection.ts` — `createInProcessTestAgentConnection` builds an in-process session (auth storage, session services, telemetry disabled) without starting a user daemon or hitting a provider.
- `web/server/src/singleton.ts` — `setBridgeForTests` / `resetBridgeForTests` swap the `globalThis`-pinned `PrimeBridge` instance per test.
- `web/server/src/__tests__/prime-bridge.test.ts` passes a stub `connectionFactory` so bridge tests never touch a live daemon.

Provider-facing handlers are tested against these doubles or against fixture registries (`web/server/src/custom-provider-store.ts` writes models.json state into a temp directory in tests).

## How to run

Run tests from the package root, not the repo root:

```bash
# One file
cd web/server && pnpm exec vitest run src/__tests__/prime-bridge.test.ts
cd web/app && pnpm exec vitest run src/lib/pi/chat-stream-state.test.ts

# Watch mode
cd web/server && pnpm exec vitest

# All tests in a workspace
pnpm --dir web --filter @prime-agent/web-server test
pnpm --dir web --filter @prime-agent/web test

# Everything web
npm run test:web        # root convenience: pnpm --dir web test
npm run test            # same thing

# e2e smoke (needs Chromium: pnpm --dir web --filter @prime-agent/web exec playwright install)
cd web/app && pnpm exec playwright test
```

There are no root-level unit tests; the root `test` script delegates to the web workspace. CI runs `web/app` and `web/server` as separate jobs with junit output (see [Development workflow](how-to-contribute--development-workflow)).

## Rules from `AGENTS.md`

- If you create or modify a test file, you MUST run that test file and iterate until it passes.
- When writing tests, run them, identify issues in either the test or implementation, and iterate until fixed.
- `npm run check` does not run tests; run them explicitly.
- Use the deterministic test doubles above. Do not use real provider APIs, real API keys, or paid tokens.

## See also

- [Patterns and conventions](how-to-contribute--patterns-and-conventions) — testing conventions and contract-test rationale
- [Debugging](how-to-contribute--debugging) — for failures that are not test failures
- [Web API](api--web-api) — endpoints the handler tests exercise
- [Streaming chat](features--streaming-chat) — the reducer and mapper under test
