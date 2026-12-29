# Vooqi API (伍六七API)

Vooqi API is a paid, third-party hosted multi-model gateway. It is operated independently of the model vendors. The operator describes upstream access as a self-managed account pool.

## Configure the collection

1. Create a Vooqi account and API key at https://vooqi.xyz/.
2. Set `VOOQI_API_KEY` locally. The committed value is empty and marked secret.
3. Keep `VOOQI_BASE_URL` as `https://vooqi.xyz/v1`.
4. Replace `YOUR_KEY_VISIBLE_MODEL_ID` in `VOOQI_MODEL` with a model available to that key and its model group.
5. Check current model permissions, prices and balance before sending the Chat Completions request. Sending a request may incur usage charges.

The example sends the documented short prompt `只回复 OK` with `stream: false`. Available models depend on the account, key and model group; the placeholder does not name a guaranteed model.

## Authentication and references

- Header: `Authorization: Bearer {{VOOQI_API_KEY}}`
- Base URL and authentication: https://vooqi.xyz/docs/#base-url
- Request example: https://vooqi.xyz/docs/#first-request
- Current model groups and pricing: https://vooqi.xyz/model-plaza?embedded=1

## Validation

Prepared from the provider's public documentation and checked statically for JSON structure and variable references. No live API request was made.
