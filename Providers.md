# Providers

Cairn talks to every provider through one interface, so `/provider` lists them all and `/model` lists what each one serves. Pick a provider and its page tells you how to connect, how the model list is built, and the quirks worth knowing before a long session.

- [[Anthropic|Provider-Anthropic]] (`anthropic`): Claude models through the Messages API, with server-side web search and prompt caching.
- [[OpenAI|Provider-OpenAI]] (`openai`): OpenAI models through chat completions. Search only on the `-search-preview` variants.
- [[ChatGPT|Provider-ChatGPT]] (`chatgpt`): A ChatGPT subscription through the Responses API, with OAuth login and server-side search.
- [[xAI|Provider-xAI]] (`x-si`): Grok models through the Responses API, with server-side search.
- [[OpenRouter|Provider-OpenRouter]] (`openrouter`): OpenRouter's resale of many vendors under `vendor/model` ids.
- [[OpenGateway|Provider-OpenGateway]] (`opengateway`): GitLawb OpenGateway's resale of many vendors; its `auto` router is not offered.
- [[DeepSeek|Provider-DeepSeek]] (`deepseek`): DeepSeek models through its Anthropic-compatible endpoint, with server-side search.
- [[OpenCode Go|Provider-OpenCode-Go]] (`opencode-go`): OpenCode's Zen gateway, paid and free tiers on two surfaces.
- [[Meta|Provider-Meta]] (`meta`): Meta's Muse models through the Meta Model API.
- [[Nous Portal|Provider-Nous-Portal]] (`nous-portal`): Nous Research's subscription gateway.
- [[Cohere|Provider-Cohere]] (`cohere`): Cohere's native Chat API v2.
- [[Ollama|Provider-Ollama]] (`ollama`): Local models on your own machine, no key needed.
- [[CLIProxyAPI|Provider-CLIProxyAPI]] (`cliproxyapi`): A local proxy that turns other tools' subscription logins into an API.
- [[Custom providers|Provider-Custom]] (`your name`): Your own endpoint in the OpenAI or Anthropic dialect.

## How credentials work

- `/provider` walks you through connecting one, and `/auth` manages what is stored.
- `/auth key <provider>` saves an API key to the OS keyring; `/auth login <provider>` runs a browser login where the provider supports one (ChatGPT, xAI, Meta).
- Every provider also reads its documented environment variable, which wins for a headless run.
- `/auth status` shows what is connected, and `/auth logout <provider>` removes it.

## How model lists work

Lists are fetched from the provider, not shipped in the binary, so a new model appears without an update. A provider that cannot be reached yields an empty or minimal list rather than a stale one. Context windows come from the same source, which means a provider that under-reports a window is shown as it reports it.

[[中文文档|Providers-zh]]
