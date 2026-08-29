# Packages

Active contributors: Mario Zechner, kt, Armin Ronacher, Zachary BENSALEM

The repository contains two separate package workspaces managed by two different package managers. The root is an npm workspace whose only member is `packages/fleet-prime`, the thin launcher package. The web product lives in `web/`, an isolated pnpm workspace with four packages: `app`, `server`, `design`, and `protocol`. Nothing in `web/` is an npm workspace member, and nothing under `packages/` is a pnpm workspace member.

## Purpose

Split the repo into a minimal, release-packable root (the launcher and its pinned runtime dependencies) and a self-contained web product (the Qredence UI). The split enforces the core architectural rule: browser code talks HTTP only, and [web/server](web-server/index.md) is the single adapter layer allowed to import the pinned `prime-agent` runtime.

## Directory layout

| Path | Package manager | Contents |
| --- | --- | --- |
| `package.json` (root) | npm 11.10+ | `workspaces: ["packages/fleet-prime"]`; tooling devDependencies (Biome, esbuild, tsx, husky, TypeScript); release/check scripts |
| `packages/fleet-prime/` | npm | [@qredence/fleet-prime](packages--fleet-prime): launcher bin, pinned runtime tarball dependencies, production `dist/web` bundle |
| `web/package.json` | pnpm 11.15.1 | Workspace root `@prime-agent/web-workspace`; declares `packageManager: pnpm@11.15.1` |
| `web/pnpm-workspace.yaml` | pnpm | Workspace member list plus all pnpm 11 policy settings |
| `web/app/` | pnpm | `@prime-agent/web`: TanStack Start app (routes, browser chat state) |
| `web/server/` | pnpm | `@prime-agent/web-server`: adapter layer, the only `prime-agent` importer |
| `web/design/` | pnpm | `@prime-agent/web-design`: React component library |
| `web/protocol/` | pnpm | `@prime-agent/web-protocol`: typed wire contract and zod schemas |

## The two-package-manager split

The root workspace uses npm; `web/` uses pnpm 11. Each manager owns its lockfile: `package-lock.json` at the root and `web/pnpm-lock.yaml` in the web workspace. Both lockfiles independently pin the `prime-agent` tarball, and [the runtime check](packages--fleet-prime#the-runtime-pin) verifies they agree with `PRIME_AGENT_RUNTIME.json`.

Rules that follow from the split:

- Install with `npm install` at the repo root, then `pnpm install` inside `web/` (or `pnpm --dir web install` from anywhere).
- Never run `npm install` inside `web/`, and never run `pnpm install` at the repo root. Running pnpm at the root rewrites `node_modules` to a pnpm layout and drops a stray `pnpm-workspace.yaml` (with placeholder `allowBuilds` values) plus `pnpm-lock.yaml` at the root. If that happens, delete both files and re-run `npm install` at the root.
- Invoke pnpm from outside `web/` only via `pnpm --dir web ...`, which is how every root script reaches the web workspace (`dev:web`, `build:web:release`, `check:web`, `check:rendering`, `test:web`).

Why `web/` is isolated: pnpm 11 features the web product relies on are configured in `web/pnpm-workspace.yaml` rather than `.npmrc`. That file lists the four workspace members and carries the supply-chain policy: `minimumReleaseAge: 10080` (7 days, matching the root `.npmrc`), `trustPolicy: no-downgrade` (with documented exclusions for `@pierre/theme@2.0.0` and `semver@6.3.1`), `blockExoticSubdeps: false` so the signed runtime tarball's own pinned R2 subdependencies resolve, `allowBuilds` gating native/postinstall builds (`esbuild`, `zeromq`, `@openuidev/lang-core`, and the `prime-agent` tarball allowed; `koffi`, `protobufjs`, `@google/genai` blocked), `publicHoistPattern` for the Vite/TanStack/Tailwind toolchain, and `overrides` unifying `shiki` at 4.4.2 and patching `nanoid` for GHSA-2v37-7h3g-55p8. Keeping these settings inside `web/` means the root npm workspace never needs to understand them, and the web workspace never picks up root-level resolution.

## Dependency direction

Inside `web/`, dependencies only point downward:

- `app` depends on `design`, `protocol`, and `server` (all `workspace:*`). It mounts server handler functions under its `/api` routes and renders design components.
- `server` depends on `protocol` plus the pinned runtime tarballs (`prime-agent`, `@earendil-works/pi-agent-core`, `@earendil-works/pi-ai` at the same R2 URLs as `PRIME_AGENT_RUNTIME.json`).
- `design` depends only on `protocol` (plus UI libraries). It never imports `server` or engine code.
- `protocol` depends on nothing in the workspace; its only runtime dependencies are `zod`, `@asteasolutions/zod-to-openapi`, and `@openuidev/lang-core`.

`packages/fleet-prime` is not imported by any web package. It pins the same three runtime tarballs as `web/server` and hosts the production build output (`dist/web`) produced from the `app` build.

```mermaid
graph TD
    APP["@prime-agent/web (web/app)"] --> DESIGN["@prime-agent/web-design (web/design)"]
    APP --> PROTO["@prime-agent/web-protocol (web/protocol)"]
    APP --> SERVER["@prime-agent/web-server (web/server)"]
    DESIGN --> PROTO
    SERVER --> PROTO
    SERVER --> PRIME["prime-agent tarball (pinned runtime)"]
    SERVER --> CORE["@earendil-works/pi-agent-core tarball"]
    SERVER --> AIPKG["@earendil-works/pi-ai tarball"]
    FLEET["@qredence/fleet-prime (packages/fleet-prime)"] --> PRIME
    FLEET --> CORE
    FLEET --> AIPKG
    FLEET -. bundles dist/web from the app build .-> APP
```

The forbidden direction is the reverse of the architectural rule: `app` and `design` browser code must never import `prime-agent`, and `protocol` must never import from any sibling. See [Architecture](overview--architecture) for the full layer map.

## Package pages

| Page | Package | One-line purpose |
| --- | --- | --- |
| [Fleet launcher](packages--fleet-prime) | `@qredence/fleet-prime` | Thin launcher that pins the runtime tarballs, starts the production web host, and passes through to the upstream CLI |
| [Web protocol](packages--web-protocol) | `@prime-agent/web-protocol` | The single typed contract between browser and server: stream events, zod schemas, error envelopes, artifact validation |
| [Web server](web-server/index.md) | `@prime-agent/web-server` | Adapter layer that imports `prime-agent`: PrimeBridge, event mapper, HTTP handlers, daemon connection |
| [Web app](web-app/index.md) | `@prime-agent/web` | TanStack Start app: routes, `/api` wrappers, browser chat state and hooks |
| [Web design](web-design/index.md) | `@prime-agent/web-design` | React component library: chat shell, tool cards, workspace panels, OpenUI renderer |

## Key source files

| File | Role |
| --- | --- |
| `package.json` | Root npm workspace definition, tooling devDependencies, cross-workspace scripts |
| `packages/fleet-prime/package.json` | Launcher package manifest with pinned tarball dependencies |
| `web/package.json` | pnpm workspace root, `packageManager` pin |
| `web/pnpm-workspace.yaml` | pnpm 11 workspace members and supply-chain policy |
| `PRIME_AGENT_RUNTIME.json` | Runtime pin manifest cross-checked against both lockfiles |

## Related

- [Architecture](overview--architecture): browser, adapter, and engine layer map
- [Fleet launcher](packages--fleet-prime): how the runtime pin is verified and released
- [Release pipeline](deployment--release-pipeline): building and packing the launcher artifact
- [How to contribute](how-to-contribute--patterns-and-conventions): workspace conventions in day-to-day work
