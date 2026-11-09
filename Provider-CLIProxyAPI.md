# CLIProxyAPI

`cliproxyapi` talks to a local CLIProxyAPI instance, which turns subscription logins from other command-line tools into an OpenAI-compatible surface.

## Connect

- Run the proxy, then `/provider` and pick CLIProxyAPI, or set `CAIRN_PROVIDER=cliproxyapi`.
- Base URL: `http://127.0.0.1:8317/v1`, overridable with `CLIPROXY_BASE_URL`. Key: `CLIPROXY_API_KEY`, optional, since keyless proxies work.

## Models

Models are whatever the proxy serves, which depends on the subscriptions linked into it.

## Notes

- Claude Code, Codex, Gemini and Grok logins can all be behind it.
- Muse Spark ids use `/v1/responses`, because the proxy's chat translation drops encrypted reasoning.
- The API key header is only sent when a key is configured.

[Back to the provider list|Providers]
