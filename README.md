## Sandro Augusto

Tech Lead and senior software engineer, based in São Paulo, Brazil (UTC−3).

More than ten years building products in TypeScript, Node.js and React: event-driven back ends serving over 20 million users, authentication systems, and the public-facing sites of a global consumer brand. Today I lead the engineering team behind Pinterest's subsites.

**[sandroaugusto.dev](https://sandroaugusto.dev)** · [LinkedIn](https://www.linkedin.com/in/sandro-oliveira-augusto)

### Experiments I publish

I write about questions I can test, and keep the code, the data and the results in the open so the numbers can be checked.

- **[semantic-cache-false-hits](https://github.com/SandroAugusto/semantic-cache-false-hits)**: how often does a semantic cache serve the answer to a different question? In three embedding models, questions that differ in one detail score closer than true paraphrases, and neither an LLM judge nor a cross-encoder escapes the trade-off on real questions. [Article](https://sandroaugusto.dev/writing/semantic-cache-false-hits/)
- **[liquidity-pool-analyzer](https://github.com/SandroAugusto/liquidity-pool-analyzer)**: the textbook formula for how long a price stays in a range, tested on two years of public prices. A large part of the error I first saw came from how I was measuring. [Article](https://sandroaugusto.dev/writing/time-in-range/)
- **[idempotency-under-failure](https://github.com/SandroAugusto/idempotency-under-failure)**: how many double charges does each idempotency design let through? Seven designs against a fake payment provider on Postgres, under injected crashes, slow providers and client retries. In progress: the first results are in the repository, the article is not written yet.
- **[mcp-agent-runtime](https://github.com/SandroAugusto/mcp-agent-runtime)**: a study project, an agent runtime over MCP on Cloudflare Workers with two tools, `search` and `execute`.

### How I work

A hypothesis stated before the result, and kept in the text when it turns out wrong. Automated review on every pull request, with the review rules in the repository. Figures in an article come from files a workflow committed, not from a notebook.
