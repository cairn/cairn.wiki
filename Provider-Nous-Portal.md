# Nous Portal

`nous-portal` runs Nous Research's subscription gateway, a plain OpenAI-compatible endpoint.

## Connect

- Run `/provider` and pick Nous Portal, or set `CAIRN_PROVIDER=nous-portal`.
- API key: `NOUS_API_KEY`, or `/auth key nous-portal`.

## Models

The catalog is live from `https://inference-api.nousresearch.com/v1`, filtered to entries that name the chat completions surface.

## Notes

- Reasoning effort comes from each model's declared levels and is sent as `reasoning_effort`.
- The request is deliberately plain: no `session_id`, no `prompt_cache_key`, no `cache_control`.
- An unreachable or unauthenticated catalog yields an empty list, never a hardcoded one.

[Back to the provider list|Providers]
