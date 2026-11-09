# OpenRouter

`openrouter` runs any model OpenRouter resells, under OpenRouter's `vendor/model` ids.

## Connect

- Run `/provider` and pick OpenRouter, or set `CAIRN_PROVIDER=openrouter`.
- API key: `OPENROUTER_API_KEY`, or `/auth key openrouter`.

## Models

The list is live from OpenRouter. Ids keep the vendor prefix, as in `deepseek/deepseek-v4-pro`.

## Notes

- Web search runs server-side through OpenRouter's own tool.
- Pricing is only read for entries under OpenRouter's own namespace, never for a route joined to an upstream's entry.
- Names and windows can be enriched from models.dev, which is a different catalog from OpenRouter's own list.

[Back to the provider list|Providers]
