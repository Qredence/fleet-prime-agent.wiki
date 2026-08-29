# Maintainers

Subsystem ownership for Qredence/fleet-prime-agent. `CODEOWNERS` (`.github/CODEOWNERS`) assigns everything in the repository to a single owner:

```
* @zochory
```

Recent contributors below are derived from commit authorship on `origin/main` over the last 90 days (bot accounts excluded). Note that this repository went through the de-vendor migration in late August 2026, so engine-package history before August 27 (`packages/coding-agent`, `packages/ai`, `packages/tui`, `packages/agent`, `prime-agent-runtime/`) reflects the vendored upstream era and is not included here; those directories no longer exist.

## Subsystem ownership

| Subsystem | Official owners (CODEOWNERS) | Recent contributors (last 90d, origin/main) | Last activity |
| --- | --- | --- | --- |
| `web/server` (adapter: PrimeBridge, event mapper, daemon runtime) | @zochory | Zachary BENSALEM (33) | 3 hours ago |
| `web/app` (TanStack Start app, `/api` routes) | @zochory | Zachary BENSALEM (38) | 6 hours ago |
| `web/design` (component library) | @zochory | Zachary BENSALEM (37) | 6 hours ago |
| `web/protocol` (wire contract, zod schemas) | @zochory | Zachary BENSALEM (26) | 3 hours ago |
| `packages/fleet-prime` + `scripts/` (launcher, release, runtime checks) | @zochory | Zachary BENSALEM (18), kt (8), Zochory (1) | 2 hours ago |
| `.github` + `.circleci` (CI workflows) | @zochory | Zachary BENSALEM (16), kt (5), Seth Karten (1) | 2 hours ago |
| `docs` + `plans` (ADRs, architecture docs) | @zochory | Zachary BENSALEM (4) | 2 weeks ago |

Counts are commits touching each path; `packages/fleet-prime` + `scripts` and `.github` + `.circleci` are combined path queries. The `kt` and `Seth Karten` commits in `scripts/` and `.github` date from the vendored era (release packing, bench scripts, workflow updates for the old package layout) before the de-vendor migration deleted the engine packages they mostly touched.

Author identities in the git history overlap: `Zachary BENSALEM` and `Zochory` share one email, and `kt`, `Seth Karten`, and `Sebastian Müller` map to two shared commit emails, so the effective human set behind the table is smaller than the name list suggests.

## Ownership conventions

- Everything in the repository ultimately lands with the CODEOWNERS default (`@zochory`); there are no directory-scoped overrides.
- Engine behavior (providers, models, daemon protocol, CLI) is upstream-owned in `PrimeIntellect-ai/prime-agent` and reaches this repo only as the pinned tarball in `PRIME_AGENT_RUNTIME.json`. Upgrades follow the checklist in `AGENTS.md` and the runtime pin flow in [fleet-prime](packages--fleet-prime).
- Changes to the wire contract (`web/protocol`) require updating `web/server` and running the daemon-runtime and bridge parity tests in the same PR, per the adapter contract in `web/docs/architecture/fleet-adapter-contract-v1.md`.

## Related

- [Tooling](how-to-contribute--tooling): checks and hooks used in the review workflow
- [Dependencies](reference--dependencies): who manages dependency updates (dependabot + min-release-age)
- [Security](security): security-sensitive surfaces under owner review
