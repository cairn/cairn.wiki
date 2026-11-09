# Nous Portal

`nous-portal` 使用 Nous Research 的订阅网关，一个普通的 OpenAI 兼容端点。

## 连接

- 运行 `/provider` 选择 Nous Portal，或设置 `CAIRN_PROVIDER=nous-portal`。
- API 密钥：`NOUS_API_KEY`，或 `/auth key nous-portal`。

## 模型

目录实时来自 `https://inference-api.nousresearch.com/v1`，只保留声明了 chat completions 接口的条目。

## 说明

- 推理强度取自每个模型声明的档位，以 `reasoning_effort` 发送。
- 请求刻意保持朴素：不带 `session_id`、`prompt_cache_key` 或 `cache_control`。
- 目录不可达或未认证时列表为空，绝不回退到硬编码列表。

[返回提供商列表|Providers-zh]
