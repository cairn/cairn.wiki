# OpenAI

`openai` runs OpenAI models through the chat completions API.

## Connect

- Run `/provider` and pick OpenAI, or set `CAIRN_PROVIDER=openai`.
- API key: `OPENAI_API_KEY`, or `/auth key openai`.

## Models

The list comes from `GET https://api.openai.com/v1/models`. Choose one with `/model`.

## Notes

- There is no general server-side search here. Only the `-search-preview` model variants search.
- Images are supported.
- Reasoning effort is sent per model, as `reasoning_effort`.

[Back to the provider list|Providers]
