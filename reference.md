# Reference

Active contributors: Zachary BENSALEM, kt, Seth Karten, Sebastian Müller

Lookup pages for the configuration surfaces, persistent data structures, and dependency inventory of Fleet Prime Agent. Architecture and behavior are covered in [Architecture](overview--architecture); these pages answer "what does X read, write, or pin".

| Page | Contents |
| --- | --- |
| [Configuration](reference--configuration) | Environment variables, engine state files under `~/.prime/agent/`, repository config files (`PRIME_AGENT_RUNTIME.json`, `biome.json`, `web/pnpm-workspace.yaml`, `.npmrc`, tsconfigs), and launcher flags |
| [Data models](reference--data-models) | The persistent structures Fleet owns: `fleet-projects.json`, `presentation.json`, managed attachments, plan presentations, session store resolution, and engine JSONL transcripts |
| [Dependencies](reference--dependencies) | Per-package dependency inventory, the dual npm/pnpm workspace layout, the engine tarball pinning chain, and the supply-chain policy (min-release-age, dependabot, `allowBuilds`) |

Related reference material outside this section:

- HTTP endpoint reference: [Web API](api--web-api)
- Launcher package: [fleet-prime](packages--fleet-prime)
- Session presentation rendering: [Session presentation](primitives--session-presentation)
- Loopback posture and sandboxing: [Security](security)
