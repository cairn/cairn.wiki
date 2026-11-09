# Meta

`meta` 通过 Meta Model API 以 Responses 方言调用 Meta 的 Muse 模型。

## 连接

- 运行 `/provider` 选择 Meta，或 `/auth login meta`。
- 凭据顺序：已保存的密钥、`MUSE_API_KEY`、`META_MODEL_API_KEY`、`muse login` 铸出的密钥，最后是钥匙串。

## 模型

模型实时拉取，只保留可对话的 Muse 模型；分词、图像和语音模型不会列出。

## 说明

- 请求发往 `https://api.meta.ai/v1/responses`。
- Muse Spark 总是推理，加密的推理项会在后续轮次回传；不回传时长对话会在状态句之后停住。
- 推理强度默认 `high`。

[返回提供商列表|Providers-zh]
