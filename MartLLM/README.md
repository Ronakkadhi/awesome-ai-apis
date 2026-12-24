# MartLLM API Collection
MartLLM is a marketplace of image, video, music and speech models. Several sellers offer each model and a request is served by one of their offers at the price it quotes, so the same model can cost different amounts at different times.

## Authentication
- **Type:** Bearer Token
- **Header:** `Authorization: Bearer {{MARTLLM_API_KEY}}`
- **Keyless option:** `{{MARTLLM_BASE_URL}}/mcp/public` answers `tools/list`, `list_models` and `quote` with no key

## Documentation
- **API Docs:** https://martllm.com/docs
- **Pricing:** https://martllm.com/llm-api-pricing
- **Rate Limits:** Varies by seller and model

## Getting Started
1. Create a key in https://martllm.com/dashboard (no free tier, **$5 minimum top-up**, failed calls cost nothing)
2. Set `MARTLLM_API_KEY`
3. Test with "List Models" (keyless, returns real ids)
4. Copy a `black-forest-labs/...` id from the result into `MARTLLM_IMAGE_MODEL`
5. "Quote An Image" returns the price before anything is charged

## Note
Both requests use the keyless MCP endpoint for their examples, so they run before a key exists. `/v1/models` is the OpenAI-shaped equivalent and needs the bearer key. `max_cost` is a plain number in USD and bounds that one call, not a monthly budget.
