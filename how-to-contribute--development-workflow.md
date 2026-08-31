# Development workflow

Active contributors: Mario Zechner, Zachary BENSALEM, kt

Every change follows the same cycle: branch → change → check → commit → PR → human merge. `pnpm run check` runs after any code change with full output (no tailing); all errors, warnings, and infos get fixed before committing. Tests are not part of `check` — affected vitest files run separately when required (see [testing](how-to-contribute--testing)).

```mermaid
graph LR
    A[Branch off main] --> B[Make the change]
    B --> C["pnpm run check (full output)"]
    C --> D[Run affected tests]
    D --> E[Commit with explicit paths]
    E --> F[Push and open a PR]
    F --> G{Human review}
    G -->|changes requested| B
    G -->|approved| H[Merge into main]
```

## Conventional commits

Commit subjects follow conventional commits with the affected scope, matching recent history:

- `feat(release): publish @qredence/fleet from CircleCI via trusted publishing (#100)`
- `fix(web, server): simplify session recovery and settings dialog nesting (#97)`
- `chore: refresh in-range dependencies and document upstream extract-zip advisory (#99)`
- `feat(web): add OpenUI artifact support`
- `fix(web): replace polynomial CSS url() regex with linear scanner`

When a related issue or PR exists, include `fixes #<number>` or `closes #<number>` in the message so it closes on merge. No emojis in commits, issue or PR comments, or code.

## Parallel-agent git safety

Multiple agents may work on different files in the same worktree simultaneously. The rules in `AGENTS.md` exist to keep that safe:

- Only commit files you changed in your session; run `git status` first and verify what you are staging.
- Stage by explicit path (`git add web/server/src/prime-bridge.ts`), never `git add -A` or `git add .` — those sweep up other agents' work.
- Never run `git reset --hard`, `git checkout .`, `git clean -fd`, or `git stash` (it stashes everyone's uncommitted work). Never `git commit --no-verify`.
- Push with `git pull --rebase && git push`; never force-push. If a rebase conflict lands in a file you did not modify, abort and ask the user.

## PR etiquette

From `docs/guides/github-workflow.md` and `CONTRIBUTING.md`:

- One logical change per PR, containing only related files, targeting `main`.
- Analyze PRs without pulling locally first.
- Post issue/PR comments through `gh pr comment --body-file` / `gh issue comment --body-file` — never multi-line markdown via `--body` in a shell command. Preview the exact text before posting, and post exactly one final comment unless asked otherwise. If a comment posts malformed, delete it immediately, then post one corrected comment.
- Keep comments concise, technical, and in the user's tone.
- Add the existing labels that best describe the affected Fleet surface; multi-surface issues get all relevant labels.
- Complete the checklist in `.github/PULL_REQUEST_TEMPLATE.md`: read `CONTRIBUTING.md` and `AGENTS.md`, `pnpm run check` passes, tests added or updated for the changed behavior, changelog entry, only related changes.

## Changelog fragments for packages/fleet-prime

`.github/workflows/changelog-fragment.yml` fails any PR that changes `packages/fleet-prime/src/` without adding a fragment: a new direct child of `packages/fleet-prime/.changes/` named after the branch slug (release tooling ignores nested paths), containing one release-note bullet, e.g. `- Fixed the frobnicator dropping input on resize.` The `no-changelog` label opts out, and PRs changing more than 3000 files must be split so the check can see the changes. Do not add changelog or change fragments to copied upstream directories — Fleet changes are summarized in PRs and release notes.

## Cutting a release

The short version from `docs/guides/releasing.md`:

1. Upgrade the runtime pin in `PRIME_AGENT_RUNTIME.json` if needed, then `pnpm install` and `pnpm run check`.
2. Build and pack: `pnpm run build:web:release && pnpm run release:pack` (authorized release builds only — `pnpm run build` is off-limits for routine agent work).
3. Push a `v*` tag. The CircleCI `release` workflow builds, re-runs `check` with `PRIME_RUNTIME_VERIFY_TARBALL=1`, stamps the version, packs, smoke-tests the tarball, publishes `@qredence/fleet` to npm via trusted publishing, and creates the GitHub release. Prime Agent itself is never published from Fleet.

Details: [release pipeline](deployment--release-pipeline).
