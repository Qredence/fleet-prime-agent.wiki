# Contributing

Active contributors: Mario Zechner, kt, Zachary BENSALEM

How work is organized in this repository: where fleet code may live, how to pick tasks, what a completed change looks like, and the git safety rules that make parallel agents possible.

## Repository philosophy

Fleet Prime Agent is two things in one repository:

- **The Qredence fleet product** — the web interface and its glue. Fleet-owned code lives ONLY in `web/` (pnpm workspace: `web/app`, `web/design`, `web/protocol`, `web/server`), `scripts/`, and root-level files (`AGENTS.md`, `install.sh`, `fleet-prime.sh`, `.github/`, `.circleci/`, `biome.json`, `.npmrc`, `doctor.config.jsonc`, workflows).
- **The upstream engine** — `packages/{ai,agent,tui,coding-agent}` and `prime-agent-runtime/` are a byte-for-byte copy of `PrimeIntellect-ai/prime-agent` at the tag pinned in the root `UPSTREAM` manifest. They are never edited locally; `npm run check:upstream` fails CI on any drift.

Consequence: an engine bug or feature is fixed upstream (`PrimeIntellect-ai/prime-agent`) and consumed here through `node scripts/sync-upstream.mjs --apply <tag>`. A fleet bug is fixed in `web/`, `scripts/`, or root files directly. If you find yourself editing a file under `packages/` or `prime-agent-runtime/` to fix a product problem, stop — that change will be rejected by `check:upstream`.

The boundary inside the web stack matters too: only `web/server` may import `@earendil-works/*` engine packages. `web/app/src` and `web/design/src` talk HTTP (NDJSON + SSE) exclusively, against the contracts in `web/protocol/src/chat-protocol.ts`.

## Picking work

- Issues carry `pkg:*` labels marking affected packages: `pkg:agent`, `pkg:ai`, `pkg:coding-agent`, `pkg:tui`. Add every relevant label when an issue spans several.
- A label pointing at a vendored package usually means the fix belongs upstream; the local work is then verifying the synced result against the fleet adapter.
- Anything touching the public engine surface the adapter consumes — `createAgentSession`, `AgentSessionEvent`, `ExtensionUIContext`, `IpythonKernelProvisioner`, `SessionManager` — or the daemon protocol constants implies coordinated `web/server` changes in the same PR.

## PR expectations

- Work happens on feature branches until the user approves the result. Never merge PRs on your own initiative.
- Stage files by explicit path (`git add web/server/src/foo.ts`). `git add -A` and `git add .` are forbidden — see below.
- Commit messages follow the existing conventional-style prefixes visible in `git log`: `fix(web):`, `feat(web-server):`, `feat(web-app):`, `chore(deps):`, `ci(circleci):`, `fix(coding-agent):`. Include `fixes #<number>` or `closes #<number>` when the change resolves an issue.
- No emojis anywhere: commits, PR titles, comments, code.
- The husky pre-commit hook runs the entire `npm run check` pipeline before every commit, so have the tree green before you attempt to commit.

## Definition of done

A change is done when all of the following hold:

1. `npm run check` passes end to end (upstream integrity, Biome, `tsgo`, installer static checks, browser smoke bundle, rendering contract checks, web typecheck). Get the full output, no tail.
2. Tests covering the touched areas are written AND actually executed. `npm run check` does NOT run tests. Engine tests run per-package with vitest; web tests run with `pnpm --dir web test`.
3. The adapter contract is respected: if the change touches the engine-to-browser surface, `web/docs/architecture/fleet-adapter-contract-v1.md` was reviewed and `web/server` updated in the same PR.
4. No vendored path drifted: `git status` shows nothing under `packages/` or `prime-agent-runtime/` unless it came from a `sync-upstream.mjs --apply`.
5. New dependency updates respect the 7-day minimum release age (`min-release-age=7` in `.npmrc`); urgent security patches override explicitly with `npm install --min-release-age=0 <pkg>`.

## Multi-agent git safety summary

Multiple agents may work on different files in the same tree simultaneously. The rules exist so nobody destroys a colleague's uncommitted work:

Allowed and expected:

- `git status` before every stage; track exactly which files YOU created or modified this session.
- `git add <explicit-path>` listing only your files. It is always fine to include `packages/ai/src/models.generated.ts` alongside your files when a build regenerated it.
- `git pull --rebase` before pushing; resolve conflicts only in your own files.

Forbidden outright:

- `git add -A`, `git add .` — sweeps up other agents' work.
- `git reset --hard`, `git checkout .`, `git clean -fd` — destroy uncommitted/untracked changes.
- `git stash` — stashes ALL changes including other agents' work.
- `git commit --no-verify` — bypasses the required pre-commit checks.
- Force push, ever.

If a rebase conflicts inside a file you did not modify, abort and ask instead of resolving it.

## Related pages

- [Development workflow](how-to-contribute--development-workflow) — branch, commit, rebase, review, and upstream-sync PR handling
- [Testing](how-to-contribute--testing) — what to run for each layer and what never to run
- [Debugging](how-to-contribute--debugging) — runtime debugging runbook and common failure recoveries
- [Tooling](how-to-contribute--tooling) — the `npm run check` pipeline decomposed
- [Patterns and conventions](how-to-contribute--patterns-and-conventions) — hard boundaries and code style rules
- [Overview](overview) — what the product is
