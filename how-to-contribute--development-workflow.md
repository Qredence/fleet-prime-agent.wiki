# Development workflow

Active contributors: Mario Zechner, kt, Zachary BENSALEM

The branch/commit/PR cycle for fleet changes, plus how automated upstream-sync PRs are handled.

## Branches

- All work happens on feature branches created from `main`. Work stays on the branch until everything matches the user's requirements; merges into `main` require explicit user approval. Never merge PRs by yourself.
- Branch names in the repo follow the pattern `chore/upstream-sync-vX.Y.Z` for automation and free-form names for human work.

## Committing

1. Run `git status` and confirm you are only staging files YOU changed in this session. Multiple agents may have uncommitted work in the same tree.
2. Stage with explicit paths only:

   ```bash
   git add web/server/src/event-mapper.ts
   git add web/server/src/__tests__/event-mapper.test.ts
   ```

   Never `git add -A` or `git add .`. It is always fine to include `packages/ai/src/models.generated.ts` when a build regenerated it alongside your actual change.
3. Let the husky pre-commit hook run. `.husky/pre-commit` executes the full `npm run check`, then restages any staged file that formatting modified — do not bypass it, ever (`--no-verify` is forbidden).
4. Commit message style follows the existing log (`git log --oneline`):

   | Form | Used for |
   | --- | --- |
   | `fix(web): ...` / `fix(web-server): ...` / `fix(web-app): ...` | bug fixes, scoped by workspace |
   | `feat(web-protocol): ... (#76)` | new capability PRs, PR number appended |
   | `fix(coding-agent): ... (#48)` | rare engine-side fixes (upstream exceptions) |
   | `chore(deps): bump <pkg> from X to Y in /web (#60)` | dependabot updates |
   | `ci(dependabot): ...`, `ci(circleci): ...` | CI config changes |
   | `chore: sync vendored engine to upstream vX.Y.Z` | upstream syncs (automation) |

5. When a commit closes an issue, put `fixes #<number>` or `closes #<number>` in the message so GitHub closes it on merge.

## Pushing and rebasing

- Before pushing: `git pull --rebase && git push`.
- Never force push.
- If a rebase conflict appears in a file you did not modify, stop and ask the user. Resolve conflicts only inside your own files.
- The forbidden operations list (`reset --hard`, `checkout .`, `clean -fd`, `stash`) exists because they destroy other agents' uncommitted work. There is no situation where they are the right answer here; if the tree seems stuck, report it.

## Review expectations

- Analyze PRs without pulling them locally first.
- Reviews focus on: adapter-contract impact (does this change what crosses the `web/server` boundary?), vendored-path purity (no drift under `packages/` or `prime-agent-runtime/`), test coverage of touched behavior, and dependency freshness (7-day rule).
- Issue/PR comments: write the full text to a temp file and post with `gh issue comment --body-file` / `gh pr comment --body-file`; never pass multi-line markdown through `--body`. Preview before posting, post exactly one final comment, and delete-and-repost once if a comment turns out malformed.
- Comments are concise and technical, written in the user's tone, no emojis.

## Upstream-sync PR handling

The scheduled `upstream-sync` workflow (`.github/workflows/upstream-sync.yml`, cron `17 4 * * *`) detects a newer upstream tag than the root `UPSTREAM` manifest pins, then opens a PR automatically:

1. Creates branch `chore/upstream-sync-vX.Y.Z` (skips silently if it already exists).
2. Runs `node scripts/sync-upstream.mjs --apply v$NEW_TAG`, then `npm install`.
3. Generates an adapter-impact report with `node scripts/sync-upstream.mjs --report v$NEW_TAG` and embeds its first 12,000 characters in the PR body.
4. Commits exactly `UPSTREAM`, `packages`, `prime-agent-runtime`, `package-lock.json` as `chore: sync vendored engine to upstream vX.Y.Z`.

When you pick up such a PR:

- Read the embedded report. Pay attention to the "adapter-consumed public surface" section (diffs of `src/index.ts` exports across all four engine packages) and the "daemon protocol constants" section (`DAEMON_PROTOCOL_VERSION` / `DAEMON_SCHEMA_REVISION`).
- If either shows changes to what `web/server` consumes (`createAgentSession`, `AgentSessionEvent`, `ExtensionUIContext`, `IpythonKernelProvisioner`, `SessionManager`) or bumps a daemon constant, update `web/server` in the SAME sync PR and review `web/docs/architecture/fleet-adapter-contract-v1.md`.
- Follow up with `npm install`, `npm run check`, and per-package test runs before approval.

Manual syncs use the same script: `--report <tag>` previews, `--apply <tag>` performs, `--verify` confirms integrity. Emergency engine patches are done on a dedicated branch, never on main, and treated as temporary until upstream ships an equivalent fix.

## Related pages

- [Contributing](how-to-contribute) — philosophy and definition of done
- [Testing](how-to-contribute--testing) — which suites to run before review
- [Tooling](how-to-contribute--tooling) — what each check stage does
- [Release pipeline](deployment--release-pipeline) — what happens after merge
