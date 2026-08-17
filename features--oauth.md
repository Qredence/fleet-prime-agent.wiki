# OAuth

Provider sign-in via OAuth tokens (`packages/ai/src/providers/oauth/`). Login functions return `OAuthCredentials` (not saved to disk by default, per `packages/ai/src/env-api-keys.ts`). Credentials resolve dynamically (`getApiKey`) for long-running sessions where tokens may expire mid-run (e.g., GitHub Copilot). Storage removed from `packages/ai` (see changelog); callers must persist credentials themselves.

Related: [Providers and models](features--providers-and-models), [AI providers](packages--ai--providers)
