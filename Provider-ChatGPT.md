# ChatGPT

`chatgpt` runs a ChatGPT subscription through the Responses API. It needs an OAuth login; a plain OpenAI API key cannot authenticate it.

## Connect

- Run `/provider` and pick ChatGPT, or `/auth login chatgpt`.
- For headless setups, `OPENAI_CODEX_ACCESS_TOKEN` and `OPENAI_CODEX_ACCOUNT_ID` are read instead.

## Models

The subscription decides which models are offered. Choose one with `/model`.

## Notes

- Web search runs server-side.
- Reasoning items are replayed across turns, and provider state survives a compaction.
- Billing is the subscription's own quota, not token pricing.

[Back to the provider list|Providers]
