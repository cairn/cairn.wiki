# 自定义提供商

自定义提供商是你自己的端点，支持 OpenAI chat-completions 方言或 Anthropic Messages 方言。

## 连接

- 运行 `/provider`，选择 Add custom provider 并按提示填写；或在配置文件 `custom_providers` 下添加条目。
- 凭据：`api_key` 字段、`api_key_env` 指定的环境变量，或通过选择器保存的钥匙串条目。

## 模型

模型 id 由你的端点决定；模型、上下文窗口和输出上限都在同一条配置里设置。

## 说明

- 配置项包括 `dialect`、`base_url`、`model`、`context_window`、`context_limit` 和 `max_output_tokens`。
- 自定义端点在选择器、代理循环和 ACP 里与内置提供商完全一致。
- 自定义端点没有网页搜索。

[返回提供商列表|Providers-zh]
