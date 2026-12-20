# SealedIn

Privacy-focused AI router with no account, email or registration required, offering uncensored models and abliterated routes. Its free public MCP endpoint exposes model discovery, prices and API documentation without an API key; inference is separate and prepaid.

Open `catalog.json` and send the public GET request to discover current model IDs, routes and token prices. No API key, variables or request body are required. This request does not run inference or incur model charges.

Inference uses a prepaid API key; see [API documentation](https://sealedin.ai/docs). The [public MCP integration](https://sealedin.ai/mcp) is free and read-only. Read the [trust model](https://sealedin.ai/trust) for attestation and upstream assumptions.
