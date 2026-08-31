# How to contribute

Active contributors: Mario Zechner, Zachary BENSALEM, kt

Fleet Prime Agent is a pnpm workspace around the pinned upstream Prime Agent engine: the Fleet-owned surface is the web stack (`web/app`, `web/design`, `web/server`, `web/protocol`) plus the launcher package `packages/fleet-prime`. Two documents are required reading before any change: `AGENTS.md` (technical rules, commands, dependency policy) and `CONTRIBUTING.md` (process). Environment setup — Node >= 22.12, pnpm 11, `pnpm install`, the `fleet-agent` shim — is covered in [getting started](overview--getting-started). One hard rule up front: never run `npm install` at the repo root; it drops a `package-lock.json` and rewrites `node_modules` to an npm layout.

## The guide map

- [Development workflow](how-to-contribute--development-workflow) — the branch → change → `pnpm run check` → commit → PR → human-merge cycle, conventional commits with real examples from the log, the parallel-agent git safety rules, PR etiquette from `docs/guides/github-workflow.md`, the changelog-fragment requirement for `packages/fleet-prime`, and how a release gets cut.
- [Testing](how-to-contribute--testing) — what `pnpm run check` validates and what it deliberately does not (tests), per-package vitest from the package root, the deterministic test-double rule for web-server adapter tests, the Playwright smoke specs, and the QA skill suites that drive the real app.
- [Debugging](how-to-contribute--debugging) — tier by tier: client tests under happy-dom, web-server tests with the in-process adapter, the running app under tmux or `fleet-agent --host/--port`, bundle-contract failures, runtime-pin verification, and the react.doctor waiver registry.
- [Tooling](how-to-contribute--tooling) — the toolchain inventory: pnpm 11 workspace rules and npm-install recovery, Biome, Vite 8 with the rolldown pin, esbuild server bundling, vitest/Playwright, the 7-day dependency cooldown and trust policy, the GitHub Actions / CircleCI split, and the `scripts/` directory.
- [Patterns and conventions](how-to-contribute--patterns-and-conventions) — the working agreement for every change: HTTP-only browser code, no vendored engine source, import and keybinding rules, dependency policy, and validation gates.

## Agents open PRs, humans merge

Merging is human-first by design. `CONTRIBUTING.md`: maintainers review and merge; contributors do not merge their own PRs. `docs/guides/github-workflow.md` states it flatly: never merge PRs by yourself. Agents own everything up to the review — analyze PRs without pulling locally, push feature branches, leave concise comments in the user's tone — and then stop. The merge into `main` always waits for a human.
