# Dependencies

Two install worlds plus one Python project. Versions below were read from
manifests on 2026-08-25; the lockfiles are root `package-lock.json` (npm) and
`web/pnpm-lock.yaml` (pnpm 11).

## Root npm workspace

`package.json` at the repo root. Node >= 22.8.0 required. Workspaces:
`packages/*` plus four example-extension packages under
`packages/coding-agent/examples/extensions/`. The vendored engine packages
publish upstream as `@earendil-works/*` and are consumed in-tree via
workspace links.

| Dependency | Version | Why it is notable |
| --- | --- | --- |
| `@earendil-works/pi-coding-agent` | `^0.8.0` | the engine CLI, declared as a runtime dep of the root so the packed `prime-agent` bin resolves; same version as the `UPSTREAM` pin |
| `react`, `react-dom` | exactly `19.2.8` | exact pin shared by engine rendering paths |
| `get-east-asian-width` | `^1.6.0` | engine text-width measurement for TUI layout |
| `use-sync-external-store` | `1.6.0` | external-store bridging used by engine React surfaces |
| `@biomejs/biome` | `2.5.5` | lint + format gate (`npm run check`) |
| `typescript` / `@typescript/native-preview` | `^7.0.2` / `7.0.0-dev...` | tsgo native typecheck at the root |
| `tsx`, `jiti`, `shx`, `concurrently`, `husky` | latest minors | build/dev tooling |

Engine-internal deps worth knowing live in the package manifests:

| Package | Notable dependencies |
| --- | --- |
| `packages/ai` (`@earendil-works/pi-ai`) | provider SDKs `openai` pinned `6.47.0`, `@anthropic-ai/sdk ^0.91.1`, `@google/genai ^1.40.0`, `@mistralai/mistralai ^2.2.0`, `@aws-sdk/client-bedrock-runtime`; `typebox ^1.3.9`, `undici`, `proxy-agent`, `zod-to-json-schema` |
| `packages/agent` (`@earendil-works/pi-agent-core`) | only `pi-ai` + `typebox` — deliberately tiny |
| `packages/coding-agent` | `zeromq ^6.1.2` (IPython kernel transport), `proper-lockfile`, `marked`, `diff`, `glob`, `yaml`, `undici`, `@agentclientprotocol/sdk ^1.3.0`, optional `@mariozechner/clipboard` |

## Web pnpm workspace (`web/`)

`web/package.json` declares `packageManager: pnpm@11.15.1`; workspace members
are `app`, `design`, `protocol`, `server`, `video` per
`web/pnpm-workspace.yaml`. Settings that matter:

- `minimumReleaseAge: 10080` (7 days in minutes) — mirrors root `.npmrc`.
- `trustPolicy: no-downgrade` with two documented excludes
  (`@pierre/theme@2.0.0`, `semver@6.3.1` — provenance regressions).
- `allowBuilds`: `esbuild`, `@openuidev/lang-core` (postinstall scripts).
- `publicHoistPattern`: `*vite*`, `*@tanstack*`, `*tailwindcss*`.
- `overrides` link the engine in-tree: `"@earendil-works/pi-ai":
  "link:../packages/ai"` (same for pi-agent-core, pi-tui,
  pi-coding-agent), plus `shiki: 4.4.2` (unify streamdown/@pierre/diffs
  highlighter types) and `nanoid: ^3.3.18` (GHSA-2v37-7h3g-55p8).

Never add `packages/{ai,agent,tui,coding-agent}` to the pnpm workspace list;
the `link:` overrides are the mechanism.

Notable dependencies by package:

| Package | Notable dependencies |
| --- | --- |
| `web/app` (`@prime-agent/web`) | TanStack Start `^1.168.26`, react-router `^1.170.16`, react-query `^5.101.1`; tailwindcss `^4.3.1` + `@tailwindcss/vite`; zod `^4.4.3`; react `^19.2.7`; vite `^8.2.1`, vitest `^4.1.9`, Playwright |
| `web/design` (`@prime-agent/web-design`) | `@assistant-ui/react` pinned `0.15.12`, `motion ^13.1.0` (Framer Motion successor), OpenUI `@openuidev/react-lang ^0.2.11`, `streamdown ^2.5.0` + `@streamdown/code`, `shiki 4.4.2` (pinned), recharts `3.9.0`, base-ui, cmdk, sonner, lucide/tabler icons, tailwind-merge |
| `web/server` (`@prime-agent/web-server`) | only the three `link:`-ed engine packages + `@prime-agent/web-protocol` + zod — the adapter stays thin by construction |
| `web/protocol` (`@prime-agent/web-protocol`) | zod `^4.4.3`, `@asteasolutions/zod-to-openapi ^8.5.0`, `@openuidev/lang-core ^0.2.7` |

## prime-agent-runtime (Python)

Hatchling project (`prime-agent-runtime/pyproject.toml`), Python >= 3.11,
wheel from `src/rlm`. Installed into the IPython kernel venv, not npm.
Locked by `uv.lock`.

| Dependency | Constraint | Role |
| --- | --- | --- |
| ipykernel | (unpinned) | kernel protocol implementation |
| mcp | `>=2,<3` | Model Context Protocol client surface inside the kernel |
| nest-asyncio | (unpinned) | nested event loops under the host process |
| tyro | (unpinned) | CLI/config parsing for the runtime shim |

## Freshness policy

All three ecosystems enforce a **7-day minimum release age** before a new
version may be resolved:

| Surface | Mechanism | Notes |
| --- | --- | --- |
| Root npm | `.npmrc` → `min-release-age=7` | affects version resolution only; already-locked versions and `npm ci` unaffected. Requires npm >= 11.10 — older npm silently ignores the key. Urgent security patch: `npm install --min-release-age=0 <pkg>` (explicit override). |
| Web pnpm | `web/pnpm-workspace.yaml` → `minimumReleaseAge: 10080` | 7 days in minutes, matching the root. Plus `trustPolicy: no-downgrade` with the two excluded entries listed above. |
| Dependabot | `.github/dependabot.yml` → `cooldown.default-days: 7` on every ecosystem entry | security-advisory PRs are exempt by Dependabot design, so CVE fixes still arrive promptly. Vendored dirs get `open-pull-requests-limit: 0`. |

Consequence: routine dependency updates always reference releases at least a
week old; a fresh upstream sync can still introduce younger transitive
versions because the vendored tree ships its own manifest.

## Overrides and pins (and why)

| Where | Override | Reason |
| --- | --- | --- |
| Root `package.json` | `rimraf: "6.1.2"` (top-level and nested under `gaxios`) | supply-chain hardening pin; mirrored identically inside `packages/coding-agent/package.json` so both resolution roots agree |
| Root `package.json` | `shell-quote: "^1.10.0"` | floor above vulnerable line |
| `packages/coding-agent/package.json` | `rimraf: "6.1.2"` (same shape) | vendored copy of the same pin — changes here must come from upstream |
| `web/pnpm-workspace.yaml` | `@earendil-works/pi-*` → `link:../packages/*` | keep nested web deps on the in-tree npm packages instead of registry builds |
| `web/pnpm-workspace.yaml` | `shiki: "4.4.2"` | unify highlighter types across streamdown / @streamdown/code / @pierre/diffs |
| `web/pnpm-workspace.yaml` | `nanoid: "^3.3.18"` | GHSA-2v37-7h3g-55p8 fix via postcss path |
| `packages/ai/package.json` | `openai: "6.47.0"` (exact) | upstream's deliberate SDK pin |
| `web/app/package.json` | `react`/`react-dom` `^19.2.7`; root pins `19.2.8` exact | web floats on 19.x, engine pins exactly |

## Update workflow

Root/web fleet deps: dependabot opens weekly PRs (cooldown-gated); humans
merge after `npm run check`. Engine deps: never bumped locally — they arrive
inside `node scripts/sync-upstream.mjs --apply <tag>`, which replaces the
vendored dirs wholesale; afterwards run `npm install` and full check.
Vendored-dir dependabot entries are disabled precisely so nothing else can
drift them (see [Configuration](reference--configuration#tooling-configs-repo-root)).
