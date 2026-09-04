# How to contribute

Active contributors: Mario Zechner, Zachary BENSALEM, kt

Fleet is a pnpm workspace around the pinned Prime Agent runtime. Read
`AGENTS.md` for engineering rules and `CONTRIBUTING.md` for the contribution
process before changing code. The [getting started](overview--getting-started)
page covers installation and the [packages](packages) page maps
ownership.

## The guide map

- [Development workflow](how-to-contribute--development-workflow) covers branches, commits,
  pull requests, Changesets, and release preparation.
- [Testing](how-to-contribute--testing) covers `pnpm run check`, Vitest, Playwright, and
  deterministic adapter doubles.
- [Debugging](how-to-contribute--debugging) covers bundle failures, daemon attachment,
  runtime-pin checks, and React Doctor waivers.
- [Tooling](how-to-contribute--tooling) maps the workspace, scripts, dependency policy, and
  CI.
- [Patterns and conventions](how-to-contribute--patterns-and-conventions) explains package
  boundaries, protocol evolution, privacy, errors, and validation.

## Agents open pull requests, humans merge

Keep one logical change per pull request. Describe the behavior, affected
packages, and validation in the pull request. Maintainers review and merge;
contributors do not merge their own pull requests. Security issues go through
the private process in `SECURITY.md`.
