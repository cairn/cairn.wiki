# OpenCode Go

`opencode-go` runs OpenCode's Zen gateway, which resells several vendors under `vendor/model` ids.

## Connect

- Run `/provider` and pick OpenCode Go, or set `CAIRN_PROVIDER=opencode-go`.
- API key: `OPENCODE_GO_API_KEY` (or `OPENCODE_API_KEY`, the name the OpenCode CLI uses), or `/auth key opencode-go`.

## Models

Default is `deepseek-v4.1-flash`.

## Notes

- Paid ids are served from `/zen/go/v1`; most free ids live on the plain `/zen/v1` gateway.
- Which gateway serves an id follows the catalog, not the `free` in its name: the same model can have different ids on the two gateways.
- A `:free` or `-free` suffix is part of the real id and is never stripped.

[Back to the provider list|Providers]
