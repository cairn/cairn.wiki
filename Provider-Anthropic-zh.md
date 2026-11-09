# Anthropic

`anthropic` 通过 Anthropic Messages API 调用 Claude 模型。

## 连接

- 运行 `/provider` 选择 Anthropic，或设置 `CAIRN_PROVIDER=anthropic`。
- API 密钥：`ANTHROPIC_API_KEY`，或用 `/auth key anthropic` 存进系统钥匙串。

## 模型

模型列表来自 `GET https://api.anthropic.com/v1/models`，用 `/model` 选择。

## 说明

- 网页搜索在 Anthropic 服务器上执行，不需要额外密钥。
- 提示缓存依赖显式的 `cache_control` 断点。
- 思考块会和签名一起回传，所以会话中途换提供商会丢掉它们。

[返回提供商列表|Providers-zh]
