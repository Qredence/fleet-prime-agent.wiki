# Maintainers

Who owns what. This page closes the wiki.

Official ownership comes from `.github/CODEOWNERS`, which contains exactly one
line — `* @zochory` — so every path in the repository has the same code owner.
The "recent contributors" columns therefore carry the real signal: they are
derived from `git log origin/main --no-merges` per subsystem (top non-bot
authors by commit count, trailing 90 days at time of collection,
2026-08-25).

Two facts frame every row:

- **Historical volume is upstream.** The engine under `packages/` was imported
  verbatim from `PrimeIntellect-ai/prime-agent`, so its all-time commit leaders
  are upstream authors — Mario Zechner dominates (e.g. 2,054 commits touching
  `packages/coding-agent`, 1,038 `packages/ai`), followed by kt, Armin
  Ronacher, and Markus Ylisiurunen. Those numbers measure the vendored import,
  not local work.
- **Recent work splits along the product boundary.** Over the trailing 90 days
  kt leads engine-side churn (sync-driven), while Zachary BENSALEM authored
  essentially all fleet web commits. Sebastian Müller, Seth Karten, and
  Florian Brand are also active engine-side in the window. Bots
  (`github-actions[bot]`, `dependabot[bot]`) are excluded below.

## Ownership table

| Subsystem | Official owners (CODEOWNERS) | Recent contributors (last 90 days, commits) | Last activity |
| --- | --- | --- | --- |
| Engine `packages/ai`, `packages/agent`, `packages/tui`, `packages/coding-agent` | `@zochory` | kt (~390 across the four pkgs), Zachary BENSALEM (~57), Sebastian Müller (~70, concentrated in `coding-agent`), Seth Karten (~65), plus Kevin Thomas, samsja; all arrives via upstream sync | 2026-08-23 |
| `prime-agent-runtime/` (Python kernel shim) | `@zochory` | kt (4), Sebastian Müller (4), Seth Karten (3), Zachary BENSALEM (1) | 2026-08-23 |
| `web/app` (`@prime-agent/web`) | `@zochory` | Zachary BENSALEM (30) | 2026-08-25 |
| `web/design` (`@prime-agent/web-design`) | `@zochory` | Zachary BENSALEM (32) | 2026-08-25 |
| `web/server` (`@prime-agent/web-server`) | `@zochory` | Zachary BENSALEM (18) | 2026-08-25 |
| `web/protocol` (`@prime-agent/web-protocol`) | `@zochory` | Zachary BENSALEM (15) | 2026-08-25 |
| `scripts/` + `.github/` CI | `@zochory` | Zachary BENSALEM (18), kt (13), Seth Karten (1), Zochory (1); all-time also Mario Zechner (29 scripts / 53 `.github`) | 2026-08-25 |
| `docs/` + root files (`package.json`, `biome.json`, `tsconfig*.json`, `.npmrc`, `UPSTREAM`, `AGENTS.md`, `README.md`, `install.sh`, `fleet-prime.sh`) | `@zochory` | kt (44), Zachary BENSALEM (44), Seth Karten (6), Sebastian Müller (4), Kevin Thomas (4); all-time leader Mario Zechner (178) | docs 2026-08-15; root files 2026-08-25 |

Notes on identities: git history shows both "Zachary BENSALEM" and "Zochory"
as author names; the CODEOWNERS handle is `@zochory`. All-time counts for
`packages/*` reflect upstream authorship captured by the vendored imports and
should not be read as local maintenance effort.

Practical reading for routing changes:

- Fleet UI/adapter/protocol changes: review by Zachary BENSALEM (and the
  repo owner formally, per CODEOWNERS).
- Anything under `packages/` or `prime-agent-runtime/`: do not patch locally;
  route to upstream `PrimeIntellect-ai/prime-agent` and land it here through
  `node scripts/sync-upstream.mjs --apply <tag>` (see
  [Packages](packages#upstream-sync) and
  [Configuration](reference--configuration#upstream-manifest)).
- CI, release, and installer tooling: shared between Zachary BENSALEM and kt
  recently, with upstream-origin scripts inherited from the import.

---

End of the wiki. Start at [Overview](overview), or jump back to
[Reference](reference).
