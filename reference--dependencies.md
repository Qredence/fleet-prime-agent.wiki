# Dependencies

**Active contributors:** Mario Zechner, kt, Zachary BENSALEM

## Posture

| Area | Choice | Notes |
| --- | --- | --- |
| Workspace toolchain | pnpm 11 (`pnpm@11.15.1`), single root `pnpm-lock.yaml` | `npm install` at the root corrupts the layout; recovery in `docs/guides/web-interface.md`. |
| Runtime floor | Node `>=22.12.0` | Enforced in both root and `packages/fleet-prime` `engines`. |
| Lint/format | Biome 2.5.5 (pinned) | Runs in `pnpm run check` with `--error-on-warnings`. |
| Bundler | Vite 8.2.2 with rolldown (rolldown pinned to 1.2.4) | Bundle contract enforced by `web/app/scripts/check-bundle-budget.mjs`. |
| Web framework | TanStack Start 1.168.49, Router 1.170.32, Query 5.102.2 | React 19.2.8. |
| Server bundling | esbuild 0.28.1 (pinned) | Bundles `web/server` into `packages/fleet-prime/dist/web/server/server.js`. |
| Tests | Vitest 4.1.11 + happy-dom; Playwright 1.62.1 for smoke | Web-server tests use deterministic doubles, never real providers. |
| Types | TypeScript ^6.0.3 per package; root devDeps use 7.0.2 / `@typescript/native-preview` | `pnpm -r typecheck` runs via `check:web`. |

## Key runtime dependencies per package

- `web/app` (`@prime-agent/web`): `@tanstack/react-start` / `react-router` / `react-query`, `react`/`react-dom` 19.2.8, `tailwindcss` 4.3.3 (+ `@tailwindcss/vite`), `zod` 4.4.3, and the three workspace packages (`@prime-agent/web-server`, `-design`, `-protocol`).
- `web/design` (`@prime-agent/web-design`): `@base-ui/react` 1.7.0, `motion` 13.1.1, `lucide-react` 1.33.0, `@openuidev/react-ui` 0.13.8 + `@openuidev/react-lang` 0.2.14, `streamdown` 2.5.0 + `@streamdown/code` 1.1.1, `shiki` 4.4.2 (pinned), `@pierre/diffs` 1.3.5, `recharts` 3.9.0 (exact), `cmdk`, `lottie-react`, `next-themes`, `tailwind-merge`, `class-variance-authority`, `tw-animate-css`, `tw-shimmer`.
- `web/server` (`@prime-agent/web-server`): `prime-agent`, `@earendil-works/pi-agent-core`, `@earendil-works/pi-ai` — all three exact tarball URLs from the pinned 0.8.1 release on Qredence's R2 mirror — plus `zod`. This is the only package that imports the engine.
- `web/protocol` (`@prime-agent/web-protocol`): `zod` 4.4.3, `@asteasolutions/zod-to-openapi` 8.5.0 (registers `.openapi()` on the shared zod instance), `@openuidev/lang-core` 0.2.15.
- `packages/fleet-prime` (`@qredence/fleet`): the same three pinned engine tarballs (so a global install is self-contained), `react`, `react-dom`, `use-sync-external-store`. Ships `bin/fleet-prime.mjs` and `dist/web`.

## The pinned runtime

`PRIME_AGENT_RUNTIME.json` records `prime-agent` 0.8.1, its release tarball URL, and a SHA-256 (`46c24db1782dd31adc35d5c6cbcc75564faba6ced3bf2ccf03d836ee77134475`). The engine is never vendored or republished: `web/server` and the launcher install the exact same checksum-pinned tarball, and `scripts/check-prime-agent-runtime.mjs` (the `check:runtime` step of `pnpm run check`) fails if the manifest, either `package.json` pin, or the lockfile specifier drift; with `PRIME_RUNTIME_VERIFY_TARBALL=1` (the CircleCI release setting) it additionally downloads the tarball and verifies SHA-256 against the manifest and SHA-512 against the lockfile integrity. This is what makes the [daemon protocol](api--daemon-protocol) version-exact: the handshake constants come from the pinned package itself.

## Supply-chain pins

Pinned via `overrides` in `pnpm-workspace.yaml`:

| Pin | Type | Reason | Removal condition |
| --- | --- | --- | --- |
| `rolldown: 1.2.4` | Build-tool pin | 1.2.5 (Vite 8's bundler) re-chunks the client graph: the app shell merges into one eager chunk and the eager graph grows ~24%, tripping `check:bundle`. | Upstream chunking settles and the bundle contract passes on a newer rolldown. |
| `cytoscape: 3.34.0` | Trust pin | 3.34.1 was published without provenance where 3.34.0 had it (trust downgrade). | Provenance is restored on a newer release. |
| `shiki: 4.4.2` | Type-unification pin | Unifies highlighter types: streamdown's `.d.ts` imports `shiki`, `@streamdown/code` pins 3.x, `@pierre/diffs` pins 4.x. | The three packages converge on one shiki major. |
| `rimraf: 6.1.2` (+ `gaxios>rimraf`) | Security pin | Force a patched transitive version. | Upstream trees move past the vulnerable range. |
| `nanoid: ^3.3.18` | Security pin | GHSA-2v37-7h3g-55p8: nanoid < 3.3.18 can loop indefinitely (via postcss). | Upstream resolves ≥ 3.3.18 naturally. |
| `shell-quote: ^1.10.0` | Security pin | Force a patched transitive version. | Upstream resolves ≥ 1.10.0 naturally. |

## Policies

- **Release-age gate**: `minimumReleaseAge: 10080` (7 days in minutes) in `pnpm-workspace.yaml`; Dependabot's cooldown in `.github/dependabot.yml` matches. Never bypass it for routine updates; an urgent security patch younger than 7 days requires the explicit override documented in `AGENTS.md`.
- **Trust policy**: `trustPolicy: no-downgrade` with documented exclusions (`@pierre/theme@2.0.0`, `semver@6.3.1`, `semver@5.7.2`, `undici-types@6.21.0`) — lockfile entries that lost provenance where earlier versions had it; revisit after upstream restores provenance.
- **Build scripts**: `allowBuilds` whitelists which dependencies may run install scripts (esbuild, the pinned prime-agent tarball, zeromq, biome, the TS native preview) and explicitly denies `@google/genai`, `koffi`, `protobufjs`. `blockExoticSubdeps: false` is required because the upstream runtime tarball declares its own pinned R2 tarballs.
- **Bundle budget as a dependency constraint** (`web/app/scripts/check-bundle-budget.mjs`): route-entry gzip must stay ≥ 30% below the 1,058,534-byte baseline; the eager graph must stay ≤ 460,800 bytes gzip (450 KiB) and ≤ 5% above the accepted 352,192-byte baseline; forbidden eager chunks include `openui-renderer`, `settings-dialog`, `markdown-code`, `artifacts-panel`, `resources-panel`, `session-insights-panel`, `workspace-panel`; eager code must not contain Recharts or Shiki implementation. Any dependency that changes chunking (see rolldown) is judged against these numbers.

## Known advisory

**GHSA-jmr9-qjv8-65gv (high)** — `extract-zip <= 2.0.1` unvalidated symlink path traversal, reachable through the pinned runtime's dependency tree (`packages/fleet-prime > prime-agent > extract-zip`, `web/server > prime-agent > extract-zip`). No patched release exists (latest extract-zip is 2.0.1, from 2020), so it cannot be fixed from Fleet — there is no version to override to. Documented in `docs/guides/upstream-runtime.md`; recheck on every `PRIME_AGENT_RUNTIME.json` bump and report upstream if the new release still resolves 2.0.1.
