# Tooling

Active contributors: Mario Zechner, kt, Zachary BENSALEM

The `npm run check` pipeline stage by stage, plus the surrounding tooling: husky hooks, dependabot policy, CI division of labor, doctor config, and the QA skill integration.

## The check pipeline

Root definition (`package.json`):

```
npm run check = check:upstream && biome check --write --error-on-warnings .
              && tsgo --noEmit && check:installer && check:browser-smoke
              && check:rendering && check:web
```

Stages run in order and stop at the first failure. It does NOT run tests.

### 1. `check:upstream` — vendored engine integrity

Runs `node scripts/sync-upstream.mjs --verify`. It verifies the tag in the root `UPSTREAM` manifest resolves to the pinned SHA (fetching it from `manifest.repoUrl` if missing), then diffs the vendored paths (`packages/ai`, `packages/agent`, `packages/tui`, `packages/coding-agent`, `prime-agent-runtime`) against the tag — including untracked files.

- Failure output lists each path as `drifted:` or `untracked:` followed by "N vendored path(s) differ from upstream <tag>".
- Build-regenerated files listed in `generatedPaths` (`packages/ai/src/models.generated.ts`) are reported but ignored.
- Fix by reverting local edits under vendored paths; a real sync uses `--report <tag>` then `--apply <tag>`.

### 2. Biome — format + lint with autofix

`biome check --write --error-on-warnings .` formats and lints, rewriting files in place. Warnings are fatal.

`biome.json` highlights:

- Formatter: tabs, indent width 3, line width 120.
- Linter preset `recommended`, with deliberate relaxations: `noNonNullAssertion` off, `noExplicitAny` off, `useOptionalChain` off, `noUnsafeOptionalChaining` off; `useConst` enforced at error level; Node import protocol not required.
- File includes are an explicit allowlist (`packages/*/src|test/**/*.ts`, coding-agent examples, `web/*/src/**/*.ts`) rather than everything — generated files (`models.generated.ts`, `routeTree.gen.ts`), test-sessions, and node_modules stay out of scope.

Because `--write` mutates files, run check before staging so the husky hook's restage picks up formatting changes cleanly.

### 3. `tsgo --noEmit` — typecheck

The native TypeScript compiler preview (`@typescript/native-preview`) over the root `tsconfig.json`, which maps path aliases into the vendored package sources (`@earendil-works/pi-ai` -> `packages/ai/src/index.ts`, etc.) and includes all four engine packages' src and tests. This is the only place the engine's internal type graph is checked against itself; web workspaces have their own `tsc --noEmit` in stage 7.

Failure looks like ordinary TS diagnostics; per repo rules, never fix them by deleting functionality when upgrading the dependency would do, and never use inline/dynamic imports for types.

### 4. `check:installer` — install.sh static audit

`node scripts/check-source-installer.mjs --static` reads `install.sh` and enforces two lists:

- Required markers present: the Qredence GitHub URL, `git clone`, `npm ci`, `--frozen-lockfile`, `npm run build`, `scripts/build-web-release.mjs`, `npm link --force .`
- Release-only behavior absent: `PRIME_AGENT_DOWNLOAD_BASE_URL`, `R2_PUBLIC_BASE_URL`, `install-beta.sh`, global `npm install -g --no-fund`

It also shell-syntax-checks the script with `sh -n`. A deeper `--smoke` mode (not part of check; exposed as `npm run test:source-installer`) actually runs the installer end to end against a temp mirror, verifying clone, build, reuse-without-reclone, and global linking.

### 5. `check:browser-smoke` — browser bundle probe

`node scripts/check-browser-smoke.mjs` esbuild-bundles `scripts/browser-smoke-entry.ts` for the browser platform (externalizing only `@opentelemetry/api`). Any Node-only module reachable from the entry fails the bundle; errors go to a temp log whose path is printed.

### 6. `check:rendering` — rendering contract checks

From the repo root:

```
pnpm --dir web --filter @prime-agent/web-design run check:message-identities
pnpm --dir web --filter @prime-agent/web-design run check:openui
```

Inside `web/design` these expand to five executable specs (`web/design/scripts/`):

| Script | What it proves |
| --- | --- |
| `message-turn-identity-check.tsx` | `UserTurn` / `AssistantTurn` still accept the legacy flat props (source compatibility) and tool element keys stay stable |
| `generate-openui-contract.ts --check` | Generated `web/protocol/src/openui-signatures.ts` and `openui-schema.generated.json` match the live OpenUI library spec (Biome-formatted output) |
| `openui-render-check.tsx` | OpenUI components render headlessly without throwing |
| `component-contract-check.ts` | Component-level contract invariants hold |
| `agent-plan-contract-check.ts` | Plan presentation invariants hold |

Note the asymmetry: the repo-root `check:rendering` runs the first two; the fuller set lives in `web/package.json`'s own `check:rendering` (all four design checks). Use the web-level one when touching design components.

### 7. `check:web` — web workspace typecheck

`pnpm --dir web run typecheck` -> `pnpm -r --if-present typecheck`, i.e. `tsc --noEmit` in `web/app`, `web/design`, `web/protocol`, and `web/server` independently. This is where adapter-boundary types get verified: if an upstream sync changed an export shape that `web/server` consumes, this stage usually catches it after your edits.

## Husky pre-commit hook

`package.json` declares `"prepare": "husky"`. `.husky/pre-commit`:

1. Snapshots staged files via `git diff --cached --name-only`.
2. Runs the FULL `npm run check` (all seven stages above).
3. On failure: aborts the commit ("Checks failed").
4. On success: restages every previously staged file that Biome's `--write` modified, then passes.

Consequences: commits are slow by design; never bypass with `--no-verify`; run `npm run check` yourself before committing to avoid surprise reformatting of files you did not intend to touch.

## Dependabot and dependency cooldown

`.github/dependabot.yml`:

- Root npm ecosystem: weekly, `cooldown.default-days: 7` (matching `.npmrc` `min-release-age=7`), limit 5 open PRs, ignores engine-managed deps declared inside vendored packages (`@anthropic-ai/sdk`, `@google/genai`, `@mistralai/mistralai`, `chalk`, `esbuild`).
- `/web` npm ecosystem: weekly, same 7-day cooldown.
- GitHub Actions ecosystem: weekly, 7-day cooldown.
- Vendored directories (`/packages/ai`, `/packages/agent`, `/packages/tui`, `/packages/coding-agent`): `open-pull-requests-limit: 0`, which disables version-update PRs entirely — engine dependencies change only through upstream sync.

`.npmrc` carries the local enforcement: `min-release-age=7`. Requires npm >= 11.10 (older npm silently ignores it). Security exceptions: `npm install --min-release-age=0 <pkg>`. The web side mirrors the policy in `web/pnpm-workspace.yaml` (`minimumReleaseAge: 10080` minutes, plus trust-policy settings).

## CI division: CircleCI vs GitHub Actions

GitHub Actions (`.github/workflows/`):

- `ci.yml` — push/PR to main: build+check job (`npm run build:ci` then `npm run check`), a test matrix across packages (agent, ai, tui via `npm test`; coding-agent sharded 1/3..3/3 via `test:ci`, process smoke, kernel lanes needing uv), runtime python unittest lane for `prime-agent-runtime`, and the web test job (`npm run test:web`). A final gate job aggregates results.
- `nightly-process-stress.yml` — cron `0 9 * * *`: `npm run test:process-stress` with `PRIME_AGENT_STRESS_WORKERS=10`.
- `release-prime-agent.yml` — tag-driven release pipeline (see [Release pipeline](deployment--release-pipeline)).
- `upstream-sync.yml` — nightly sync PR automation (see [Development workflow](how-to-contribute--development-workflow)).

CircleCI (`.circleci/config.yml`):

- Mirrors the same gates on `cimg/node:22.23.2` with system deps installed (Cairo/Pango/jpeg/gif/rsvg, fd-find shimmed as `fd`, ripgrep): `build-check`, per-package test lanes with JUnit reporting (including the three-way coding-agent shard and kernel lane), `test-web`, and a scheduled-only `nightly-process-stress` pipeline gated on trigger type.
- Rule of thumb: both platforms run build + check + tests on every PR; GitHub Actions additionally owns releases, nightly stress, and upstream-sync automation.

## `doctor.config.jsonc`

Configuration for React Doctor (`react.doctor`) — the React health scanner used during review passes (the `react-doctor` skill). It holds documented waivers: each ignore override names the file, the suppressed rule(s), and the evidence for waiving (false positives, intentional architecture like the OpenUI component registry, or reserved future UI surfaces). When the scanner flags new diagnostics, either fix them or add a justified waiver here — do not blanket-ignore.

## QA skill integration

`.factory/skills/` contains a functional-QA family used by agents running this repo:

- `qa` — orchestrator. Reads `.factory/skills/qa/config.yaml` (environments, personas, app-to-skill routing), analyzes the git diff against the base branch, and routes to sub-skills based on changed paths: `web/app|design|protocol|server/**` -> `qa-web-app` (agent-browser), `packages/coding-agent/src/cli/**` -> `qa-cli` (tuistory), `packages/tui/**` -> `qa-tui` (tuistory).
- Scope note from the skill itself: functional/manual QA only — no lint/typecheck/vitest, which belong to CI.
- Reports land at `./qa-results/report.md` following `.factory/skills/qa/REPORT-TEMPLATE.md`.
- There are no preview deployments; the QA flow targets `localhost:3000` dev servers started from the checked-out code.

## Related pages

- [Testing](how-to-contribute--testing) — the test suites around this pipeline
- [Debugging](how-to-contribute--debugging) — recovering from check failures
- [Contributing](how-to-contribute) — definition of done
- [Release pipeline](deployment--release-pipeline) — CI beyond PRs
