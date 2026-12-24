# @architect-xyz/ai-sdk-provider

The [Architect Inference](https://architect.co/inference/) provider for the
[Vercel AI SDK](https://ai-sdk.dev). Architect Inference is an auction exchange
for LLM inference, from [Architect](https://architect.co). It auctions each
request, fixes a price cap before the first token and charges for the tokens
used. This package wraps `@ai-sdk/openai-compatible` and sends each request to
the exchange through Chat Completions. The guide is
[Vercel AI SDK](https://architect.co/inference/docs/connect-vercel-ai-sdk).

```typescript
import { generateText } from 'ai'
import { createArchitect } from '@architect-xyz/ai-sdk-provider'

const architect = createArchitect({ capUsd: 0.05, exchange: { limits: { ttft_ms: 1500 } } })

const result = await generateText({ model: architect('architect.auto'), prompt: 'Say hello.' })
console.log(result.providerMetadata?.architect?.exchange.job_id)
```

## Settings

| Setting        | Default                                 | Meaning                                                      |
| -------------- | --------------------------------------- | ------------------------------------------------------------ |
| `apiKey`       | `ARCHITECT_API_KEY`, read for each call | A key with the `spend` scope.                                |
| `baseURL`      | `ARCHITECT_BASE_URL`, then the router   | The base URL. It ends in `/v1`.                              |
| `capUsd`       | `1`                                     | Sent as `x-architect-cap-usd`. `null` sends no header.       |
| `exchange`     | none                                    | Purchasing rules for each request. A call can change fields. |
| `includeUsage` | `true`                                  | Report token counts for a stream.                            |

A call sets rules with `providerOptions: { architect: { exchange: { ... } } }`.
The fields are in the Purchasing rules guide.

## Metadata

`providerMetadata.architect.exchange` holds the `exchange` block of the response:
the job id, the provider, the status and the charge. The charge of a stream
is final only when the status is `settled`.

## Release

Each PR that changes behavior adds a changeset:

```bash
npm run changeset
```

A merge to `main` makes the release workflow open or update a "Version packages" PR.
It bumps the version and writes `CHANGELOG.md`. Merging that PR publishes the package to npm,
with provenance, and tags the release on GitHub. The workflow needs the `NPM_TOKEN` secret.

To publish by hand, run `npm run version`, then `npm run release`.

## Links

- [Architect Inference](https://architect.co/inference/): the exchange.
- [Documentation](https://architect.co/inference/docs): guides for each app and API.
- [Models](https://architect.co/inference/models): the models on the exchange and their prices.

Other open-source tools for Architect Inference:

| Repository                                                                              | What it is                                                 |
| --------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| [arc-cli](https://github.com/architect-xyz/arc-cli)                                     | The `arc` command. It runs a coding agent on the exchange. |
| [liquid-inference-guide](https://github.com/architect-xyz/liquid-inference-guide)       | Setup guides, agent skills and reference provider code.    |
| [openclaw-liquid-inference](https://github.com/architect-xyz/openclaw-liquid-inference) | The plugin for OpenClaw.                                   |
| [hermes-liquid-inference](https://github.com/architect-xyz/hermes-liquid-inference)     | The plugin for Hermes Agent.                               |
| [liquid-dify-plugin](https://github.com/architect-xyz/liquid-dify-plugin)               | The plugin for Dify.                                       |
| [liquid-dsh-plugin](https://github.com/architect-xyz/liquid-dsh-plugin)                 | The plugin for DeepSeek Harness.                           |
| [comfyui-liquid-inference](https://github.com/architect-xyz/comfyui-liquid-inference)   | The image and video nodes for ComfyUI.                     |
