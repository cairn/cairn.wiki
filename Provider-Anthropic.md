# Anthropic

`anthropic` runs Claude models through Anthropic's Messages API.

## Connect

- Run `/provider` and pick Anthropic, or set `CAIRN_PROVIDER=anthropic`.
- API key: `ANTHROPIC_API_KEY`, or `/auth key anthropic` to store it in the OS keyring.

## Models

The list comes from `GET https://api.anthropic.com/v1/models`. Choose one with `/model`.

## Notes

- Web search runs on Anthropic's servers and needs no key of its own.
- Prompt caching uses explicit `cache_control` breakpoints.
- Thinking blocks are replayed with their signature, which is why a provider switch mid-session drops them.

[Back to the provider list|Providers]
