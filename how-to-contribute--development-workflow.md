# Development workflow

Active contributors: Zachary BENSALEM, Mario Zechner, kt

Every change follows the cycle: branch, inspect, implement, validate, commit,
open a pull request, and wait for human review.

```mermaid
graph LR
    A["Branch from main"] --> B["Make focused change"]
    B --> C["pnpm run check"]
    C --> D["Run focused tests"]
    D --> E["Commit explicit paths"]
    E --> F["Open pull request"]
    F --> G["Human review and merge"]
```

## Before editing

Read `AGENTS.md`, the relevant package source, and its tests. For lifecycle,
protocol, runtime, or package-boundary work, also read
`ARCHITECTURE.md` and the relevant guide under `docs/guides/`. Preserve
pre-existing staged, unstaged, and untracked work.

## Commits and pull requests

Use a focused branch and conventional commit subject. Recent examples include
`feat(web): add first-class subagent conversation tabs`,
`fix(release): add guarded publication retry`, and
`chore(release): @qredence/fleet@0.5.5`. Link the issue or pull request in the
subject when the repository convention calls for it.

Pull requests should name the affected surface, describe user-visible
behavior, list checks and tests, and complete
`.github/PULL_REQUEST_TEMPLATE.md`. Do not merge a pull request yourself.

## Changesets

User-visible changes to `@qredence/fleet` need a Changeset unless the change
is documentation-only, CI-only, or internal and does not affect the published
package. Create one with:

```bash
pnpm changeset
```

`.github/workflows/changelog-fragment.yml` is a separate PR check, but its
current path filter targets a nonexistent package `src` directory. Treat that
workflow as a maintenance candidate rather than as the authoritative release
rule; Changesets and `scripts/check-changeset.mjs` are the current
package-release contract.

## Local validation

Run the static gate and the smallest affected behavioral tests:

```bash
pnpm run check
pnpm --filter @prime-agent/web-server exec vitest run src/__tests__/prime-bridge.test.ts
pnpm --filter @prime-agent/web test
```

Use the owning workspace for focused tests. Package, installer, and release
changes may also need `pnpm run build:web:release`,
`pnpm run check:package`, `pnpm run check:web:release`, or
`pnpm run test:release`.

## Release preparation

Changesets release preparation runs in CircleCI after validation on `main`.
`scripts/prepare-release.mjs` computes the next version, creates a
`release/fleet-v<version>` pull request, and restricts generated changes to
the package manifest, changelog, and Changeset files. After that pull request
is merged, the publication job verifies and publishes the package. See the
[release pipeline](deployment--release-pipeline).
