# Ollama

`ollama` runs models on your own machine through Ollama.

## Connect

- Start Ollama, then run `/provider` and pick Ollama, or set `CAIRN_PROVIDER=ollama`.
- No API key. Set `OLLAMA_HOST` when the daemon is not at `http://127.0.0.1:11434`.

## Models

Ids are local tags, so `llama3.2:3b` is a tag and not a checkpoint label. Pick one with `/model`.

## Notes

- There is no server-side web search; configure a SearXNG instance for search.
- Windows are whatever the daemon reports, and small local models are hidden by the picker unless you press Ctrl+S.
- Everything stays on the machine, which is the point.

[Back to the provider list|Providers]
