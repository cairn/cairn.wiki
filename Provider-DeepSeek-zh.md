# DeepSeek

`deepseek` 通过 DeepSeek 的 Anthropic 兼容端点调用 DeepSeek 模型。

## 连接

- 运行 `/provider` 选择 DeepSeek，或设置 `CAIRN_PROVIDER=deepseek`。
- API 密钥：`DEEPSEEK_API_KEY`，或 `/auth key deepseek`。

## 模型

默认模型是 `deepseek-flash`，列表来自 DeepSeek 自己的模型接口。

## 说明

- 请求发往 `https://api.deepseek.com/anthropic/v1/messages`，走 Anthropic 方言而不是 OpenAI 兼容路由。
- 网页搜索在服务端执行，`web_search` 不需要额外密钥。
- 推理强度通过 `output_config.effort` 发送。
- 前缀缓存自动生效，不发送 `cache_control` 断点。
- `deepseek-flash` 支持图片，Pro 版本会把图片替换成占位文本。

[返回提供商列表|Providers-zh]
