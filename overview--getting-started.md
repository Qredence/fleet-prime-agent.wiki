# Getting started

Requirements: Node.js >= 22.8.0, npm >= 11.10 (enforces 7-day `min-release-age` in `.npmrc`), pnpm >= 11, Python >= 3.10 (for `prime-agent-runtime`).

```bash
npm ci                   # Prime Agent workspace
pnpm install --dir web   # Qredence UI
```

Run web: `pnpm --dir web --filter @prime-agent/web dev`. Run agent CLI: `./prime-agent.sh`. See [`packages/coding-agent/README.md`](../../packages/coding-agent/README.md) for model setup (`/login`) and [`packages/ai/src/env-api-keys.ts`](../../packages/ai/src/env-api-keys.ts) for provider keys.

Related: [Architecture](overview--architecture), [Development workflow](how-to-contribute--development-workflow)
