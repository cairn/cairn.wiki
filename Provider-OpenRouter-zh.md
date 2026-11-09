# OpenRouter

`openrouter` 运行 OpenRouter 转售的模型，id 为 `vendor/model` 形式。

## 连接

- 运行 `/provider` 选择 OpenRouter，或设置 `CAIRN_PROVIDER=openrouter`。
- API 密钥：`OPENROUTER_API_KEY`，或 `/auth key openrouter`。

## 模型

列表实时来自 OpenRouter，id 保留厂商前缀，例如 `deepseek/deepseek-v4-pro`。

## 说明

- 网页搜索通过 OpenRouter 自己的工具在服务端执行。
- 只有 OpenRouter 自己命名空间下的条目才读取价格，不会借用上游条目的价格。
- 名称和上下文窗口可以从 models.dev 补齐，那是另一份目录。

[返回提供商列表|Providers-zh]
