# Perplexity Agent API

Server-side TypeScript integration for **web-grounded answers** via the official Perplexity Agent API. This repository is a small reusable backend module, **not** a frontend app.

## Capabilities

- Official `@perplexity-ai/perplexity_ai` SDK, using **POST /v1/agent** via `client.responses.create()`.
- Effort level `low` by default, explicit `web_search` tool, optional model override.
- `response.output_text` for answer text; `response.output` only for search-result metadata and URL-citation annotations.
- Multi-turn conversations via `previous_response_id`.
- Key read exclusively from server environment `PERPLEXITY_API_KEY`; sanitized errors for missing key, HTTP 401, HTTP 429 with `Retry-After`, and incomplete responses.
- Unit tests and an opt-in real smoke test that prints **HTTP status and response shape only**, never credentials or answer content.

## Requirements

Node.js 20+ and npm. Create an API key in the [Perplexity API Console](https://console.perplexity.ai).

## Install and test

```sh
npm install
npm run typecheck
npm test
```

Set the key **in your own terminal or server secrets manager**; do not commit it, paste it into chat, or expose it in browser/client code.

```sh
export PERPLEXITY_API_KEY="your-key-from-console"
test -n "$PERPLEXITY_API_KEY" && echo "API key configured"
npm run build
npm run smoke
```

The `smoke` script sends one real request. Expect HTTP 200; 401 means invalid or missing credentials; 429 means rate limiting, so honor `Retry-After`.

If the npm registry is unavailable, `npm run test:offline` runs the pure tests with an already installed TypeScript compiler. Offline tests **do not** replace SDK typechecking or a live smoke test.

## Example

```sh
npm run build
npm run ask -- "Quali sono le tendenze recenti nel mercato delle fragranze per ambiente in Italia?"
```

From another server-side TypeScript module:

```ts
import { answerWithPerplexity } from "./src/index.js";

const first = await answerWithPerplexity({
  question: "What are three current fragrance-market trends? Cite sources.",
  effort: "low",
});
console.log(first.answer, first.sources);

const followUp = await answerWithPerplexity({
  question: "Which of these trends is most relevant in Italy?",
  previousResponseId: first.id,
});
console.log(followUp.answer);
```

Adjust the relative import to your application structure; compiled JavaScript is in `dist/index.js`. **Never import into client-side browser code.**

## Project structure

```text
src/          Server-side Agent client and source extraction
tests/        Offline unit tests
scripts/      Real API smoke test
examples/     CLI example
```

## Official references

- [Docs index](https://docs.perplexity.ai/llms.txt)
- [Agent API quickstart](https://docs.perplexity.ai/docs/agent-api/quickstart)
- [Effort](https://docs.perplexity.ai/docs/agent-api/effort)
- [Tools](https://docs.perplexity.ai/docs/agent-api/tools/overview)
- [Output control](https://docs.perplexity.ai/docs/agent-api/output-control)
- [POST /v1/agent](https://docs.perplexity.ai/api-reference/agent-post)
- [SDK](https://docs.perplexity.ai/docs/sdk/overview)
- [Pricing](https://docs.perplexity.ai/docs/getting-started/pricing)
- [Rate limits](https://docs.perplexity.ai/docs/admin/rate-limits-usage-tiers)
