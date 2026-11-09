# OpenGateway

`opengateway` runs GitLawb OpenGateway's router, an OpenAI-compatible endpoint that serves several upstream vendors under `vendor/model` ids.

## Connect

- Run `/provider` and pick OpenGateway, or set `CAIRN_PROVIDER=opengateway`.
- API key: `GITLAWB_OPENGATEWAY_API_KEY` (or `OPENGATEWAY_API_KEY`), or `/auth key opengateway`.

## Models

The catalog is the gateway's own `GET https://opengateway.gitlawb.com/v1/models`, cached five minutes. Ids keep the vendor prefix, and free variants end in `:free`.

## Notes

- `auto` is a real entry: the gateway picks the cheapest capable model and bills the serving model's rate.
- Context windows are whatever the gateway publishes for that id, sometimes smaller than the model's canonical window, and reported as unknown when it publishes none.
- If the catalog cannot be reached, only `mimo-v2.5-pro` is offered.
- Images and tool support are not declared per entry, so nothing is inferred beyond the id.

[Back to the provider list|Providers]
