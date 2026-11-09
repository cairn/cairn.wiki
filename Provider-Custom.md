# Custom providers

A custom provider is your own endpoint, speaking either the OpenAI chat-completions dialect or the Anthropic Messages dialect.

## Connect

- Run `/provider`, choose Add custom provider, and answer the prompts; or add an entry under `custom_providers` in the config file.
- Credentials: the `api_key` field, the environment variable named by `api_key_env`, or the keyring entry saved through the picker.

## Models

Model ids are whatever your endpoint serves; the model, context window and output cap are set in the same config entry.

## Notes

- The config takes `dialect`, `base_url`, `model`, `context_window`, `context_limit` and `max_output_tokens`.
- A custom endpoint plugs into the picker, the agent and ACP like a built-in provider.
- No web search is available on a custom endpoint.

[Back to the provider list|Providers]
