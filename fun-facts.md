# Fun facts

Oddities and records from the git history of Qredence/fleet-prime-agent, each verified against `origin/main` at HEAD `135138f5a` (2026-08-29).

## The oldest living code is Mario Zechner's, from day one

Git blame on files present at HEAD traces their oldest lines back to the initial commit `a74c5da11` (2025-08-09), authored by Mario Zechner of pi-mono fame. Survivors with 2025-08-09 blame dates include `biome.json`, `tsconfig.base.json`, and `scripts/sync-versions.js` — a version-sync script written for a monorepo layout that no longer exists. The repo's `README.md` credits the lineage explicitly (line 116): "powered by Prime Agent, whose lineage includes pi-mono by Mario Zechner."

## Three PR numbering sequences in one history

The commit log contains three incompatible PR number spaces because the repo is a palimpsest: pi-mono-era merges past #4000 (e.g. `#4261 badlogic/kitty-image-ids`, 2026-05-07), PrimeIntellect prime-agent numbers up to `#1794` on `upstream/main` ("prepare v0.8.1 release", 2026-08-26), and Qredence's own sequence that starts over at single digits (#5 on 2026-08-13, reaching #85 by 2026-08-29). `PR #76` is therefore ambiguous: it is both "add Prime Agent presentation contracts" (2026-08-25) and, from June 2026 upstream history, "add python-backed skills".

## The UPSTREAM manifest lived for four days

The vendored-era sync machinery — `UPSTREAM` manifest, `scripts/sync-upstream.mjs`, and `.github/workflows/upstream-sync.yml` — was added in one commit (`3f13bb13a`, 2026-08-23) and the manifest it pinned was deleted in the de-vendor commit (`b31d4d8a5`, 2026-08-27). The manifest's four-day life was pinned to prime-agent `v0.8.0` with SHA `8d7deeab…`. Both leftovers are still in the tree and still reference the deleted manifest: `sync-upstream.mjs` line 21 reads `join(root, "UPSTREAM")`, and `upstream-sync.yml` line 36 does `readFileSync("UPSTREAM")`. Either would fail immediately if run.

## A 71 KB React component holds the sidebar together

`web/design/src/components/fleet-pi/session-sidebar.tsx` is the largest source file in the repo: 71,315 bytes and 2,104 lines. It grew from `web/design/src/components/fleet/session-sidebar.tsx` and was moved into the `fleet-pi` namespace by `875d1fb15` ("fold fleet namespace into fleet-pi", 2026-08-21). The second-largest is the adapter itself, `web/server/src/event-mapper.ts` (1,862 lines), whose test suite is the largest test file at 52,862 bytes.

## Bot math, with a caveat

Of 4,665 commits, 132 are authored by `[bot]` identities (2.8%): 91 `github-actions[bot]` contributor-approval commits from the upstream era (Jan–May 2026) and 41 `dependabot[bot]` dependency bumps (Jun–Aug 2026). Commits carrying a `Co-authored-by: …[bot]` trailer number 42 (0.9%), of which 41 are dependabot's own. These are lower bounds by construction: inline AI tools leave no trailer. The one machine-readable AI convention in the log is the `codex:` subject prefix — 14 commits so far, all in the Fleet era, all of the form "codex: address PR review feedback (#N)" or "codex: fix CI failure on PR #N", first appearing on 2026-08-13 for PR #5.

## This wiki is not in the repo

`droid-wiki/` is listed in `.gitignore` (line 53). The wiki you are reading lives inside the working tree, is generated, and never gets committed — the repo's documentation of record is `AGENTS.md`, `CONTEXT.md`, `README.md`, and `web/docs/`.

## Related

- [By the numbers](by-the-numbers): the full counts behind these facts
- [Lore](lore): the era timeline, including the de-vendor migration
