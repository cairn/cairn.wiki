# xAI

`x-si` runs Grok models through xAI's Responses API.

## Connect

- Run `/provider` and pick xAI, or set `CAIRN_PROVIDER=x-si`.
- Credentials: `XAI_API_KEY`, or `/auth login x-si` for a subscription login.

## Models

Choose a Grok model with `/model`.

## Notes

- Web search runs server-side.
- Images are supported.
- The provider id is `x-si`, which is what config files and `CAIRN_PROVIDER` take.

[Back to the provider list|Providers]
