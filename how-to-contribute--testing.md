# Testing

Active contributors: Mario Zechner, Zachary BENSALEM, kt

## What `pnpm run check` covers

`pnpm run check` chains five gates, in order: `check:runtime` (runtime manifest cross-checks), `biome check --write --error-on-warnings .` (lint plus formatting), `check:installer` (static checks on `install.sh`), `check:rendering` (web-design rendering contracts: message identities, OpenUI, components, agent plan contract, registries), and `check:web` (`tsc --noEmit` in every package that declares it). It does **not** run tests — tests are CI's `Test (web)` job and your responsibility for changed behavior. `AGENTS.md` forbids agents from running `pnpm run dev:web`, `pnpm run build`, and `pnpm test`; run specific vitest files only when instructed.

## Unit tests (vitest, per package)

Run from the package root:

- `pnpm --filter @prime-agent/web run test` — client tests under happy-dom.
- `pnpm --filter @prime-agent/web-server run test` — server adapter tests.
- `pnpm exec vitest run src/__tests__/specific.test.ts` — a single file, executed from the relevant package root (e.g. `cd web/server` first).
- `pnpm run test:web` at the root aggregates every package's `test` script; this is what CI runs.

The rule from `AGENTS.md`: if you create or modify a test file, you must run that file and iterate — fixing the test or the implementation — until it passes.

## Deterministic web-server test doubles

Adapter tests use the web-server's deterministic test doubles. No real provider APIs, no real API keys, no paid tokens. The mechanism is `web/server/src/in-process-test-connection.ts`, an explicit test adapter that builds a real-but-hermetic `AgentSession` — temporary agent dir, telemetry disabled, kernel prewarm stubbed — behind the same `WebAgentConnection` contract production sessions use. `PrimeBridge` tests (`web/server/src/__tests__/prime-bridge.test.ts`) inject it via `connectionFactory`, so bridge behavior is exercised without a user daemon or any provider call.

## Playwright smoke specs

`web/app/playwright/` holds Chromium smoke specs — `smoke.spec.ts` and `workspace-file-tree.spec.ts` — driven by `web/app/playwright.config.ts`: single worker, non-parallel, dev server auto-started on `127.0.0.1:3000` (an already-running server is reused), retries only on CI, trace and screenshots on failure. Run them with `pnpm run test:e2e` from `web/app`. They are not part of CI's `Test (web)` job, which runs vitest only.

## QA skill suites

`.factory/skills/` ships functional QA for the running app: `qa` (orchestrator), plus `qa-web-app`, `qa-cli`, and `qa-tui` sub-skills. The orchestrator analyzes the git diff, loads only the sub-skills for affected apps, and drives:

- **qa-web-app** — the web app through agent-browser against `localhost:3000`. This repo has no preview deployments, so the dev server is started from the checked-out code (`pnpm --filter @prime-agent/web dev`) and polled until `GET /api/health` responds.
- **qa-cli / qa-tui** — the terminal surfaces through tuistory, operated via the `droid-control` skill.

QA is interactive/manual verification only: it never runs vitest, lint, typecheck, or Playwright suites (those are CI's job), requires at least one negative or boundary test per affected app, captures text snapshots, screenshots, and WebM video evidence, and writes a standardized report to `qa-results/report.md`. Docs- or config-only diffs report `INCONCLUSIVE` and run no flows.

## TUI testing in tmux

For driving Prime Agent's interactive mode in a controlled terminal, follow
`docs/guides/tmux-testing.md`: create a dedicated session
(`tmux new-session -d -s prime-agent-test -x 80 -y 24`), start the CLI, interact
with `tmux send-keys`, capture with
`tmux capture-pane -t prime-agent-test -p`, and clean up with
`tmux kill-session`. One caution the guide is explicit about: you are often
running inside a tmux session yourself, so never kill sessions blindly.

See [debugging](how-to-contribute--debugging) for failure-oriented test selection and
reproduction steps.
