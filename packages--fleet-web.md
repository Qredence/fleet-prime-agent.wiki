# Fleet launcher

Active contributors: Zachary BENSALEM

## Purpose

The `@qredence/fleet` package publishes the user-facing launcher for Fleet
Prime. It exposes `fleet-agent` and `fleet-prime`, supports macOS and Linux,
and includes the bundled web runtime produced by
`scripts/build-web-release.mjs`. Its package boundary is defined by
`packages/fleet-web/package.json`.

## Directory layout

```text
packages/fleet-web/
├── bin/fleet-prime.mjs       # public launcher
├── dist/                     # generated web and runtime bundle
├── CHANGELOG.md              # Changesets output
├── README.md                 # package usage
├── LICENSE
└── doctor.config.jsonc       # React Doctor configuration for the package
```

## Key abstractions

| Abstraction | File | Description |
| --- | --- | --- |
| Public package manifest | `packages/fleet-web/package.json` | Declares package metadata, binaries, supported OSes, dependencies, and files allowlist |
| Launcher dispatch | `packages/fleet-web/bin/fleet-prime.mjs` | Starts the bundled web launcher, source Vite fallback, or terminal CLI |
| Source wrapper | `fleet-prime.sh` | Resolves symlinks and forwards `install` or normal launch commands |
| Source installer | `install.sh` | Installs dependencies, builds Fleet, and writes a user-local shim |

## How it works

```mermaid
graph TD
    Command["fleet-agent or fleet-prime"] --> Launcher["packages/fleet-web/bin/fleet-prime.mjs"]
    Launcher -->|"web mode"| WebBundle["packages/fleet-web/dist/web/launcher.mjs"]
    Launcher -->|"agent mode"| CliBundle["installed Prime Agent dist/bundle/cli.js"]
    Launcher -->|"unbuilt checkout"| Vite["web/app Vite dev server"]
    WebBundle --> Adapter["Fleet web/server adapter"]
    Adapter --> Daemon["Pinned Prime Agent daemon"]
```

The launcher sets `PRIME_AGENT_WORKSPACE_ROOT` to the caller's current
directory. The web launcher binds to loopback and passes signals to its child.
The source fallback exists to make a checkout usable before
`pnpm run build:web:release`; a published package requires the generated
bundle.

## Packaging and release checks

`scripts/check-package.mjs` validates the manifest, allowed package paths,
tarball metadata, and the packaged web smoke test. The package contains only
`bin/`, `dist/`, `CHANGELOG.md`, `LICENSE`, and `README.md` as declared in
`packages/fleet-web/package.json`. User-visible package changes require a
Changeset under `.changeset/`. The release process is described in
[the release pipeline](deployment--release-pipeline).

## Entry points for modification

Change launch behavior in `packages/fleet-web/bin/fleet-prime.mjs` and update
the source equivalent in `fleet-prime.sh` when both paths should stay aligned.
Change generated server packaging in `scripts/build-web-release.mjs`.
Validate package contents with `node scripts/check-package.mjs` after building.

## Key source files

| File | Purpose |
| --- | --- |
| `packages/fleet-web/package.json` | Published package contract |
| `packages/fleet-web/bin/fleet-prime.mjs` | Runtime and mode dispatch |
| `scripts/build-web-release.mjs` | Builds the distributable web launcher |
| `scripts/check-package.mjs` | Package allowlist and smoke verification |
| `install.sh` | Source installation and shim creation |
| `fleet-prime.sh` | Checkout launcher wrapper |

See [getting started](overview--getting-started) for install commands.
