# Dependencies

Root workspace (`npm`, `package-lock.json`): `packages/ai`, `agent`, `coding-agent`, `tui`. Web workspace (`pnpm`, `web/pnpm-workspace.yaml`): `app`, `design`, `protocol`, `server`. Key external deps: `zod`, `typebox`, `biome`, `vitest`, `react` 19, `tanstack/start`. 7-day minimum release age (`.npmrc` `min-release-age=7`, `web/pnpm-workspace.yaml` `minimumReleaseAge: 10080` minutes). `shiki: 4.4.2` pinned in web workspace for type consistency. Lockstep versions (`scripts/sync-versions.js`) keep all core packages at same version (`0.7.1`).

Related: [Reference index](reference), [Release pipeline](deployment--release-pipeline)
