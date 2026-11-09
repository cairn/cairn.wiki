# OpenAI

`openai` 通过 chat completions API 调用 OpenAI 模型。

## 连接

- 运行 `/provider` 选择 OpenAI，或设置 `CAIRN_PROVIDER=openai`。
- API 密钥：`OPENAI_API_KEY`，或 `/auth key openai`。

## 模型

模型列表来自 `GET https://api.openai.com/v1/models`，用 `/model` 选择。

## 说明

- 这里没有通用的服务端搜索，只有 `-search-preview` 系列模型会搜索。
- 支持图片输入。
- 推理强度按模型以 `reasoning_effort` 发送。

[返回提供商列表|Providers-zh]
