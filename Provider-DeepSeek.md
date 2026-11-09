# DeepSeek

`deepseek` runs DeepSeek's models through DeepSeek's Anthropic-compatible endpoint.

## Connect

- Run `/provider` and pick DeepSeek, or set `CAIRN_PROVIDER=deepseek`.
- API key: `DEEPSEEK_API_KEY`, or `/auth key deepseek`.

## Models

Default is `deepseek-flash`. The list comes from DeepSeek's own model API.

## Notes

- Requests go to `https://api.deepseek.com/anthropic/v1/messages`, the Anthropic dialect, not the OpenAI-compatible route.
- Web search runs server-side, so `web_search` needs no key of its own.
- Reasoning effort is sent as `output_config.effort`.
- The prefix cache is automatic, so no `cache_control` breakpoints are sent.
- Images work on `deepseek-flash`; the Pro revision replaces them with a placeholder.

[Back to the provider list|Providers]
