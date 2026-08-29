# Dependencies

Active contributors: kt, Zachary BENSALEM, Seth Karten, Sebastian Müller

Dependency inventory across the two package-manager layouts in this repository, plus the engine tarball pinning chain and the supply-chain policy. Layout rules and install commands are in [Packages](packages).

## Workspace layout

Two independent workspaces, each with its own lockfile:

| Workspace | Manager | Lockfile | Packages |
| --- | --- | --- | --- |
| repo root | npm (>= 11.10) | `package-lock.json` (325 locked packages) | `packages/fleet-prime` only; no runtime dependencies at the root |
| `web/` | pnpm 11.15.1 | `web/pnpm-lock.yaml` (4356 packages, 5085 snapshots) | `app`, `server`, `design`, `protocol` |

The split exists so the web product can use pnpm 11's supply-chain features (`minimumReleaseAge`, `trustPolicy`, `allowBuilds`) configured in `web/pnpm-workspace.yaml`, while the launcher stays a plain npm package that `npm pack` can ship. Both lockfiles independently pin the engine tarball; the [pinning chain](#engine-tarball-pinning-chain) below verifies they agree.

Install rules: `npm install` at the root, then `pnpm --dir web install`. Never `npm install` inside `web/`, never `pnpm install` at the root (it rewrites `node_modules` to a pnpm layout and drops stray lock/workspace files at the root).

## Root package.json (fleet-prime)

No runtime dependencies. devDependencies are tooling only:

| Dependency | Version | Role |
| --- | --- | --- |
| `@biomejs/biome` | `2.5.5` | Lint/format for `npm run check` (config in `biome.json`) |
| `typescript` | `^7.0.2` | Root typecheck toolchain |
| `@typescript/native-preview` | `7.0.0-dev.20260120.1` | Native (tsgo) preview compiler, pinned dev build |
| `tsx` | `^4.23.1` | Run TypeScript scripts without a build step |
| `esbuild` | `0.28.1` | Bundles the web server + launcher into `dist/web` (`scripts/build-web-release.mjs`) |
| `husky` | `^9.1.7` | Git hooks; `.husky/pre-commit` runs `npm run check` |
| `jiti` | `^2.7.0` | Runtime TS/ESM require support |
| `shx` | `^0.4.0` | Cross-platform shell commands in scripts |
| `@types/node` | `^22.10.5` | Node type definitions |

Root `overrides` force exact resolutions: `rimraf` to `6.1.2`, `gaxios`'s nested `rimraf` to `6.1.2`, and `shell-quote` to `^1.10.0`.

## packages/fleet-prime

Six dependencies, zero devDependencies. The three engine tarballs are the pinned stock runtime release; React is pinned exact because the launcher bundles the production web build and the engine's UI dependencies must resolve identically:

| Dependency | Version | Role |
| --- | --- | --- |
| `prime-agent` | `https://pub-728493de92a943e2a9b2d17b4719f318.r2.dev/releases/v0.8.1/prime-agent-0.8.1.tgz` | The upstream engine (CLI + daemon + runtime) |
| `@earendil-works/pi-agent-core` | `…/releases/v0.8.1/prime-agent-core-0.8.1.tgz` | Engine core, pinned to the same release |
| `@earendil-works/pi-ai` | `…/releases/v0.8.1/prime-agent-ai-0.8.1.tgz` | Engine provider layer, pinned to the same release |
| `react` | `19.2.7` (exact) | Bundled web UI runtime dependency |
| `react-dom` | `19.2.7` (exact) | Bundled web UI runtime dependency |
| `use-sync-external-store` | `1.6.0` (exact) | Store subscription shim used by bundled state code |

## web/ workspace

### web/app (@prime-agent/web) — 11 deps, 12 devDeps

| Dependency | Version | Role |
| --- | --- | --- |
| `@tanstack/react-start` | `^1.168.26` | The meta-framework: SSR entry, `/api` server handlers |
| `@tanstack/react-router` | `^1.170.16` | Routing (generated route tree excluded from lint/typecheck) |
| `@tanstack/react-query` | `^5.101.1` | Server state for projects, sessions, catalog |
| `react`, `react-dom` | `^19.2.7` | React 19 |
| `tailwindcss` + `@tailwindcss/vite` | `^4.3.1` | Tailwind 4 via the Vite plugin |
| `zod` | `^4.4.3` | Browser-side schema reuse from protocol |
| `@prime-agent/web-design`, `web-protocol`, `web-server` | `workspace:*` | Internal packages |

devDependencies: `vite` `^8.2.1`, `vitest` `^4.1.9` (+ `@vitest/coverage-v8`), `@playwright/test` `^1.61.1` (e2e smoke in `web/app/playwright`), `happy-dom` `^20.10.6`, `@testing-library/react` `^16.3.2`, `@vitejs/plugin-react` `^6.0.3`, `tsx`, `typescript` `^6.0.3`, `@types/node` `^25.8.0`, React type packages.

### web/server (@prime-agent/web-server) — 5 deps, 3 devDeps

| Dependency | Version | Role |
| --- | --- | --- |
| `prime-agent` | R2 tarball `v0.8.1` | The only package in the workspace that imports the engine |
| `@earendil-works/pi-agent-core`, `@earendil-works/pi-ai` | R2 tarballs `v0.8.1` | Engine core + providers, imported for types and runtime use |
| `@prime-agent/web-protocol` | `workspace:*` | Wire contract |
| `zod` | `^4.4.3` | Handler-side request validation reuse |

devDependencies: `typescript` `^6.0.3`, `vitest` `^4.1.9`, `@types/node` `^25.8.0`.

### web/design (@prime-agent/web-design) — 28 deps, 7 devDeps

The largest dependency surface. Grouped by role:

| Group | Dependencies (versions) |
| --- | --- |
| Chat primitives | `@assistant-ui/react` `0.15.12` (exact) |
| Generative UI | `@openuidev/react-ui` `^0.13.6`, `@openuidev/react-lang` `^0.2.11`, `recharts` `3.9.0`, `lottie-react` `^2.4.1` |
| Markdown/code rendering | `streamdown` `^2.5.0`, `@streamdown/code` `^1.1.1`, `shiki` `4.4.2` (exact, also pinned via workspace override) |
| Diffs | `@pierre/diffs` `^1.2.11` |
| UI primitives & styling | `@base-ui/react` `^1.6.0`, `shadcn` `4.16.1`, `cmdk` `^1.1.1`, `class-variance-authority` `^0.7.1`, `clsx` `^2.1.1`, `tailwind-merge` `^3.6.0`, `tw-animate-css` `^1.4.0`, `tw-shimmer` `^0.4.12` |
| Motion | `motion` `^13.1.0` |
| Icons/fonts | `lucide-react` `^1.21.0`, `@tabler/icons-react` `^3.41.1`, `@fontsource-variable/inter` `^5.2.8` |
| Misc | `next-themes` `^0.4.6`, `sonner` `^2.0.7` (toasts), `react-error-boundary` `^6.1.2`, `zod` `^4.4.3`, `react`/`react-dom` `^19.2.7`, `@prime-agent/web-protocol` `workspace:*` |

devDependencies: `typescript` `^6.0.3`, `tailwindcss` `^4.3.1`, `happy-dom` `^20.10.6`, `tsx` `^4.23.12`, React and Node types.

### web/protocol (@prime-agent/web-protocol) — 3 deps, 2 devDeps

| Dependency | Version | Role |
| --- | --- | --- |
| `zod` | `^4.4.3` | All request/response schemas |
| `@asteasolutions/zod-to-openapi` | `^8.5.0` | OpenAPI metadata on the zod schemas |
| `@openuidev/lang-core` | `^0.2.7` | OpenUI artifact language types and the CSP sanitizer input |

devDependencies: `typescript` `^6.0.3`, `@types/node` `^25.8.0`.

TypeScript version note: the root uses `^7.0.2`, the web packages use `^6.0.3`. Both run `tsc --noEmit` per package; there is no cross-workspace typecheck.

## Engine tarball pinning chain

The pinned engine release is verified across five files by `scripts/check-prime-agent-runtime.mjs` (runs first in `npm run check` as `check:runtime`):

```
PRIME_AGENT_RUNTIME.json          (package, version, tarball URL, sha256)
  ├─ packages/fleet-prime/package.json   deps["prime-agent"] must equal tarball URL
  ├─ web/server/package.json             deps["prime-agent"] must equal tarball URL
  ├─ package-lock.json                   node_modules/prime-agent version + resolved URL must match
  └─ web/pnpm-lock.yaml                  specifier + resolution entries must match
```

With `PRIME_RUNTIME_VERIFY_TARBALL=1` the check additionally downloads the tarball and verifies its SHA-256 against `PRIME_AGENT_RUNTIME.json` and its SHA-512 against the npm lockfile `integrity` field. The engine package also self-references its two companion tarballs (`pi-agent-core`, `pi-ai`) at the same release URL; upgrading the runtime means updating all of these in one change plus re-running installs, typechecks, and the adapter parity tests. See [fleet-prime](packages--fleet-prime) for the release flow.

## Supply-chain policy

- **min-release-age**: root `.npmrc` sets `min-release-age=7` (requires npm >= 11.10; older npm silently ignores it). `web/pnpm-workspace.yaml` mirrors it with `minimumReleaseAge: 10080` (minutes). Already-locked versions and `npm ci` are unaffected. Urgent security patches: `npm install --min-release-age=0 <pkg>`.
- **Trust policy**: pnpm `trustPolicy: no-downgrade` with documented exclusions (`@pierre/theme@2.0.0` via `@pierre/diffs@1.3.4`, `semver@6.3.1`) where existing lockfile entries lack provenance. `blockExoticSubdeps: false` because the signed engine tarball declares its own pinned R2 subdependencies.
- **Build gating**: pnpm `allowBuilds` permits `esbuild`, `zeromq`, `@openuidev/lang-core`, and the `prime-agent` tarball; blocks `koffi`, `protobufjs`, `@google/genai`.
- **Overrides**: workspace `shiki: 4.4.2` unifies highlighter types across `streamdown`/`@streamdown/code`/`@pierre/diffs`; `nanoid: ^3.3.18` patches GHSA-2v37-7h3g-55p8 (polynomial loop).
- **Dependabot** (`.github/dependabot.yml`): weekly npm (root and `/web`) and github-actions ecosystems, each with `cooldown.default-days: 7` matching the local policy and `open-pull-requests-limit: 5`. Root-level ignores for engine-managed dependencies (`@anthropic-ai/sdk`, `@google/genai`, `@mistralai/mistralai`, `chalk`, `esbuild`). The four vendored-era entries (`/packages/ai`, `/packages/agent`, `/packages/tui`, `/packages/coding-agent` with `open-pull-requests-limit: 0`) are leftovers from before the de-vendor migration; those directories no longer exist.

## Related

- [Configuration](reference--configuration): `PRIME_AGENT_RUNTIME.json`, `web/pnpm-workspace.yaml`, `.npmrc` in detail
- [Packages](packages): workspace layout and dependency direction rules
- [Tooling](how-to-contribute--tooling): how `npm run check` consumes these tools
