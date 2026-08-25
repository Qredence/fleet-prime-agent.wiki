# Testing

Active contributors: Mario Zechner, kt, Zachary BENSALEM

What test layers exist, the exact command for each, and the conventions that keep them hermetic.

## The one rule first

`npm run check` does NOT run tests. It is lint + types + static contract checks only. Running tests is a separate, explicit step. Also: NEVER run `npm test`, `npm run dev`, or `npm run build` at the repo root — the root `test` script fans out to every workspace including vendored packages and is not the supported local loop. Run specific tests from the package they live in.

## Engine packages (vendored)

All engine suites are vitest except `packages/tui`, which uses `node --test`.

| Layer | Command (run from the package directory) |
| --- | --- |
| Single file | `npx tsx ../../node_modules/vitest/dist/cli.js --run test/specific.test.ts` |
| Whole package | `npm test` inside `packages/agent`, `packages/ai`, or `packages/coding-agent` |
| TUI | `npm test` inside `packages/tui` (`node --test --import tsx test/*.test.ts`) |
| coding-agent CI lane | `npm run test:ci` (excludes the process suite) |
| Process suite | `npm run test:process` (single file `test/daemon-supervisor-process.test.ts`) |
| Process stress (nightly) | `npm run test:process-stress` with `PRIME_AGENT_STRESS_WORKERS=10` |
| Kernel-heavy ACP/state tests | `npm run test:kernel` |

Notes:

- The coding-agent `test:ci` script first runs `tsx src/core/kernel/bootstrap-cli.ts`, so kernel lanes need Python tooling available locally; plain vitest file runs do too when the touched code reaches the kernel.
- If you create or modify a test file you MUST run that exact file and iterate until it passes.

## Faux provider harness

Engine session-level tests never talk to real providers. `packages/coding-agent/test/suite/harness.ts` wires an `AgentSession` to a registered faux provider (`registerFauxProvider` from `@earendil-works/pi-ai`) with scripted response steps, a temp-dir `SessionManager`, `SettingsManager`, model registry, and optional extension factories. Helpers like `getUserTexts` / `getAssistantTexts` assert on transcript contents. Rules:

- No real provider APIs, no real API keys, no paid tokens — ever.
- New session-behavior tests go under `packages/coding-agent/test/suite/` and build on this harness.

## Regression conventions

Issue-specific regressions live in `packages/coding-agent/test/suite/regressions/` named `<issue-number>-<short-slug>.test.ts` (for example `3317-network-connection-lost-retry.test.ts`). One issue, one focused test file.

## Web workspace (vitest + testing-library)

Web unit/integration tests colocate with sources as `*.test.ts(x)`:

| Workspace | Config | Command |
| --- | --- | --- |
| `web/app` (`@prime-agent/web`) | `web/app/vitest.config.ts` — `happy-dom`, globals on, includes `src/**/*.{test,spec}.{ts,tsx}`, v8 coverage | `pnpm --dir web --filter @prime-agent/web test` |
| `web/server` (`@prime-agent/web-server`) | `web/server/vitest.config.ts` — node environment, includes `src/**/*.{test,spec}.ts` | `pnpm --dir web --filter @prime-agent/web-server test` |

Conventions:

- React hook/component tests use `@testing-library/react` (`renderHook`, `act`); see `web/app/src/lib/pi/chat-queries.test.tsx` for the pattern.
- Server-side handler tests exercise pure `Request -> Response` functions against a bridge configured for tests; `web/server/src/__tests__/prime-bridge.test.ts` shows the kernel-readiness and replay patterns.
- All web workspaces at once: `pnpm --dir web test` (this is what CI's `Test (web)` job runs via the root alias `npm run test:web`).

## Playwright e2e

Configured in `web/app/playwright.config.ts`: single Chromium project, workers 1, baseURL `http://127.0.0.1:3000` (override with `PLAYWRIGHT_BASE_URL`), retries 2 in CI. The `webServer` block boots `pnpm run dev` if nothing answers on port 3000, reusing an existing server locally.

```bash
cd web/app && pnpm exec playwright test          # whole smoke suite
pnpm exec playwright test -g "composer"          # by title substring
PRIME_REAL_ACCEPTANCE=1 pnpm exec playwright test -g "provider-backed"
```

The specs live in `web/app/playwright/smoke.spec.ts` and double as behavioral specs: welcome-state layout geometry, NDJSON turn streaming with mocked `/api/chat` routes, structured tool traces (terminal state caps, safe-source sanitization), sidebar/settings dialogs, slash and workspace-reference menus. Most tests mock API responses, so no engine or kernel is needed; one live acceptance test gates itself behind `PRIME_REAL_ACCEPTANCE=1` and requires local provider credentials.

## Rendering contract checks as executable specs

These checks fail the build when UI behavior or generated contracts drift; treat them as specs with teeth (see [Tooling](how-to-contribute--tooling) for pipeline placement):

- `check:message-identities` (`web/design/scripts/message-turn-identity-check.tsx`) type-renders legacy flat props of `UserTurn` / `AssistantTurn` so package consumers keep source compatibility.
- `check:openui` regenerates `web/protocol/src/openui-signatures.ts` and `openui-schema.generated.json` from the OpenUI library definition (`--check` mode fails on diff), then renders the library headlessly.
- `check:components` and `check:agent-plan-contract` assert component-contract and plan-presentation invariants.

Run from the repo root with `npm run check:rendering`, or individually through pnpm filters.

## Writing tests for upstream-sync adapter changes

When a sync touches adapter-consumed surface:

1. Read `node scripts/sync-upstream.mjs --report <tag>` output to identify changed exports and daemon constants.
2. Add or update mapper/reducer tests proving old frames still validate and any new optional frames round-trip: `web/server/src/__tests__/event-mapper.test.ts` (server side) and `web/app/src/lib/pi/chat-stream-state.test.ts` (client reducer side) are the canonical homes.
3. For capability-gated features, mirror the existing pattern: capability absent -> fallback path asserted; capability present -> new behavior asserted.
4. Run both web suites plus the affected engine package's tests before marking the sync PR ready.

## Related pages

- [Contributing](how-to-contribute) — definition of done
- [Debugging](how-to-contribute--debugging) — what to do when tests fail for environmental reasons
- [Tooling](how-to-contribute--tooling) — the check pipeline around the tests
- [coding-agent](packages--coding-agent) — package internals
