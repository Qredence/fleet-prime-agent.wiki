# How to contribute

Active contributors: Mario Zechner, kt, Zachary BENSALEM, Armin Ronacher

How work gets picked up, reviewed, and merged in Fleet Prime Agent. The step-by-step branch-to-PR cycle lives in [Development workflow](how-to-contribute--development-workflow); code style and architectural rules live in the sibling page [Patterns and conventions](how-to-contribute--patterns-and-conventions).

## Where work comes from

- **Issues.** Bug reports and feature requests use the templates in `.github/ISSUE_TEMPLATE/` (`bug_report.yml`, `feature_request.yml`). Blank issues are disabled (`config.yml`); the config also links to GitHub Discussions and the wiki. Templates apply the `bug` or `enhancement` label automatically. Note that the package dropdown still lists the deleted engine packages (`coding-agent`, `tui`, `agent`, `ai`) alongside `web (web chat UI)` and `installer`; pick `web` for anything in `web/` and `installer` for `install.sh` / `fleet-prime.sh`.
- **Labels.** The label set is small and generic: `bug`, `enhancement`, `documentation`, `dependencies`, `github_actions`, `good first issue`, `help wanted`, `question`, `duplicate`, `invalid`, `wontfix`, and `no-changelog`. `no-changelog` opts a PR out of the changelog fragment CI gate. There are no per-package surface labels; describe affected areas in the issue body instead.
- **Discussions.** Questions and ideas go to [GitHub Discussions](https://github.com/Qredence/fleet-prime-agent/discussions) first. Templates exist for general topics, bug reports, and feature requests (`.github/DISCUSSION_TEMPLATE/`).
- **Security.** Vulnerabilities are reported privately per `SECURITY.md`, never as public issues.

When claiming an issue, leave a comment so maintainers can assign it. `CODEOWNERS` routes all reviews to `@zochory`.

## Pull request process

From `CONTRIBUTING.md`:

- One logical change per PR, containing only related files. Split unrelated fixes into separate PRs.
- Maintainers review and merge; contributors do not merge their own PRs.
- Complete the checklist in `.github/PULL_REQUEST_TEMPLATE.md`:
  - Read `CONTRIBUTING.md` and `AGENTS.md`
  - `npm run check` passes locally
  - Tests added or updated for the changed behavior
  - A changelog entry for each affected package (see the changelog rules in [Development workflow](how-to-contribute--development-workflow))
  - The PR targets `main` and contains only related changes

Local setup for a contribution (also in `CONTRIBUTING.md`):

1. Fork and clone.
2. `npm ci` at the repo root, then `pnpm install --dir web`. Never run pnpm at the root and never run npm inside `web/` (details and the cleanup procedure for a root-pnpm accident are in [Development workflow](how-to-contribute--development-workflow)).
3. Branch, change, check, test, push, open a PR into `main`.

## Review expectations

- Reviewers focus on the boundary rules from `AGENTS.md`: browser code (`web/app/src`, `web/design/src`) must not import `prime-agent`; only `web/server` may. Wire changes need a protocol update in `web/protocol/src/chat-protocol.ts` and mapper coverage. The full set is summarized in [Patterns and conventions](how-to-contribute--patterns-and-conventions).
- `npm run check` is the baseline gate and runs in CI; it formats and fixes in place (`biome check --write`), so reviewers expect a clean diff without formatter noise.
- Engine behavior (providers, models, daemon protocol, CLI) belongs upstream in `PrimeIntellect-ai/prime-agent`. A PR that patches the pinned runtime instead of upgrading the pin will be bounced.
- Comment posting has its own etiquette in `AGENTS.md`: write the full comment to a temp file and use `gh issue comment --body-file` / `gh pr comment --body-file`, post exactly one final comment, keep it concise and technical.

## Definition of done

A change is done when:

- `npm run check` is green: runtime manifest check, Biome, installer check, rendering contract checks, and web typechecks all pass (component breakdown in [Development workflow](how-to-contribute--development-workflow)).
- Focused tests pass. `npm run check` does not run tests; run the affected suites from their package roots, e.g. `cd web/server && pnpm exec vitest run src/__tests__/prime-bridge.test.ts`. Test conventions and the runbook are in [Testing](how-to-contribute--testing).
- CI is green: GitHub Actions (`build-check`, `test-web`, `build-check-test` gate, changelog fragment) and CircleCI (`build-check`, `test-web`, `ci-success`).
- If the change touches a test file, that test file has been run and iterated until green (`AGENTS.md` is explicit about this).

## Parallel agents: git rules

Multiple agents (and humans) may work in the same worktree at once. `AGENTS.md` encodes the safety rules; they apply to every contributor:

- **Stage only your own files.** Always `git add <specific-file-paths>`. Never `git add -A` or `git add .`; those sweep up other agents' uncommitted work.
- **Verify before committing.** Run `git status` and confirm only your session's files are staged.
- **Forbidden operations.** These can destroy other agents' work and must not be used: `git reset --hard`, `git checkout .`, `git clean -fd`, `git stash`, `git add -A` / `git add .`, and `git commit --no-verify` (the pre-commit hook runs the full check chain; bypassing it is never allowed).
- **Safe push flow.** `git pull --rebase && git push`. On rebase conflicts, resolve only files you modified; if a conflict lands in someone else's file, abort and ask. Never force push.
- **Closing issues via commit.** Include `fixes #<number>` or `closes #<number>` in the commit message so the issue closes automatically on merge.

## Scope guardrails

From `AGENTS.md`: ask before removing code that appears intentional, do not preserve backward compatibility unless requested, and never remove or downgrade code to fix type errors caused by outdated dependencies (upgrade the dependency instead). See [Patterns and conventions](how-to-contribute--patterns-and-conventions) for the TypeScript, formatting, and error-handling rules reviewers hold PRs to.

## See also

- [Development workflow](how-to-contribute--development-workflow) — branch, install, dev server, checks, CI, releases
- [Testing](how-to-contribute--testing) — suites, doubles, how to run
- [Debugging](how-to-contribute--debugging) — logs and a failure runbook
- [Tooling](how-to-contribute--tooling) — scripts, configs, CI tooling
- [Getting started](overview--getting-started) — first-run setup
- [Web API](api--web-api) and [Daemon protocol](api--daemon-protocol) — the surfaces contributions usually touch
