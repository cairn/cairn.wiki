# Meta

`meta` runs Meta's Muse models through the Meta Model API, in the Responses dialect.

## Connect

- Run `/provider` and pick Meta, or `/auth login meta`.
- Credentials, in order: a saved key, `MUSE_API_KEY`, `META_MODEL_API_KEY`, the key minted by `muse login`, then the keyring.

## Models

Models are live-fetched and filtered to chat-capable Muse models; segmentation, image and voice models are not listed.

## Notes

- Requests go to `https://api.meta.ai/v1/responses`.
- Muse Spark always reasons, and the encrypted reasoning item is replayed on later turns; without it a long thread stops after a status sentence.
- Effort defaults to `high`.

[Back to the provider list|Providers]
