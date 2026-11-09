# Cohere

`cohere` runs Cohere's models through the native Chat API v2.

## Connect

- Run `/provider` and pick Cohere, or set `CAIRN_PROVIDER=cohere`.
- API key: `COHERE_API_KEY`, or `/auth key cohere`.

## Models

Chat is `POST https://api.cohere.com/v2/chat`; the model list still comes from `GET /v1/models`, filtered to chat-capable, non-deprecated entries.

## Notes

- The system prompt is a `system` role message, and history is one `messages` list; the v1 `preamble` and `chat_history` fields are gone.
- Tool calls carry ids, and tool results return as `tool` messages.
- Streaming uses the typed v2 event stream.

[Back to the provider list|Providers]
