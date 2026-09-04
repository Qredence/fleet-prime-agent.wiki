# Packages

Active contributors: Zachary BENSALEM

Fleet Prime is a pnpm workspace with five packages. The package manifests and
workspace membership are authoritative in `pnpm-workspace.yaml` and the
package files under `web/` and `packages/`.

| Package | Responsibility | Main boundary |
| --- | --- | --- |
| [Web server](web-server/index.md) | Prime Agent connection, daemon adapter, handlers, event mapping, replay, dialogs, and sidecars | The only package that imports the execution runtime |
| [Web app](web-app/index.md) | TanStack Start browser application, client state, and API route wrappers | Browser communicates through HTTP, NDJSON, and SSE |
| [Web design](web-design/index.md) | Fleet React presentation, chat components, panels, settings, tool cards, and OpenUI rendering | Consumes protocol data, not runtime objects |
| [Web protocol](packages--web-protocol) | Shared wire types, Zod schemas, provider catalog, model patterns, and Fleet contract | Shared browser/server contract |
| [Fleet launcher](packages--fleet-web) | Public `@qredence/fleet` package and `fleet-agent`/`fleet-prime` binaries | Starts the bundled web runtime or terminal mode |

The intended dependency direction is documented in
[architecture](overview--architecture). Runtime-specific work belongs in
[web server](web-server/index.md); UI-only work belongs in [web design](web-design/index.md)
or [web app](web-app/index.md).

## Build commands

The root `package.json` defines the common workspace commands:

```bash
pnpm install
pnpm run check
pnpm run build:web:release
pnpm run test:web
```

The build and validation responsibilities are described in
[tooling](how-to-contribute--tooling).
