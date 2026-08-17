# Providers and models (`packages/ai`)

19 provider implementations (`packages/ai/src/providers/`). Model registry (`packages/ai/src/models.generated.ts`) defines `Model<TApi>` with cost, context window, reasoning support (`reasoning`), thinking levels (`thinkingLevelMap`). Provider selection via `getProviders()` and `getModels()` (`packages/ai/src/models.ts`). Auth via environment keys (`packages/ai/src/env-api-keys.ts`) or OAuth (`packages/ai/src/providers/oauth/`).

Related: [AI providers](packages--ai--providers), [AI models](packages--ai--models)
