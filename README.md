# MCP Toolset Coverage Audit

Map supplied agent tasks to MCP tool names, descriptions and input fields; reveal uncovered requirements, overlapping tools and unused tools without calling any server.

[Live service](https://gptenv-x402-catalog.defcronyke.workers.dev/mcp-toolset-coverage-audit) · [Free worked example](https://gptenv-x402-catalog.defcronyke.workers.dev/mcp-toolset-coverage-audit/example) · [OpenAPI](https://gptenv-x402-catalog.defcronyke.workers.dev/mcp-toolset-coverage-audit/openapi.json)

The paid route accepts JSON at `POST https://gptenv-x402-catalog.defcronyke.workers.dev/mcp-toolset-coverage-audit/v1/check`. One successful call costs **0.04 USDC on Base**. Use the `request` object from the example to preview the x402 V2 terms without signing a payment. Review the quote before using a funded client. Keep a successful settlement receipt before retrying an uncertain call.

## Run locally

Use Node.js 22 or later. Run `npm ci` to install dependencies. The pure operation in `service.mjs` runs offline and accepts the documented JSON schema. Its inputs are defined in `request.schema.json`. The included Cloudflare Worker requires a `PAY_TO` binding containing the seller’s authorized Base receiving address.

Support: [jeremy@jeremycarter.ca](mailto:jeremy@jeremycarter.ca).
