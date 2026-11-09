# 提供商

Cairn 用同一套接口对接所有提供商，所以 `/provider` 会列出全部，`/model` 列出该提供商提供的模型。选一个提供商，页面会说明如何连接、模型列表从哪来，以及长会话前值得知道的注意事项。

- [[Anthropic|Provider-Anthropic-zh]]（`anthropic`）：通过 Messages API 调用 Claude 模型，支持服务端网页搜索和提示缓存。
- [[OpenAI|Provider-OpenAI-zh]]（`openai`）：通过 chat completions 调用 OpenAI 模型，只有 `-search-preview` 系列支持搜索。
- [[ChatGPT|Provider-ChatGPT-zh]]（`chatgpt`）：通过 Responses API 使用 ChatGPT 订阅，OAuth 登录，支持服务端搜索。
- [[xAI|Provider-xAI-zh]]（`x-si`）：通过 Responses API 调用 Grok 模型，支持服务端搜索。
- [[OpenRouter|Provider-OpenRouter-zh]]（`openrouter`）：OpenRouter 转售的众多模型，id 为 `vendor/model`。
- [[OpenGateway|Provider-OpenGateway-zh]]（`opengateway`）：GitLawb OpenGateway 转售的众多模型；不提供它的 `auto` 路由。
- [[DeepSeek|Provider-DeepSeek-zh]]（`deepseek`）：通过 Anthropic 兼容端点调用 DeepSeek 模型，支持服务端搜索。
- [[OpenCode Go|Provider-OpenCode-Go-zh]]（`opencode-go`）：OpenCode 的 Zen 网关，付费与免费分别走两个入口。
- [[Meta|Provider-Meta-zh]]（`meta`）：通过 Meta Model API 调用 Meta 的 Muse 模型。
- [[Nous Portal|Provider-Nous-Portal-zh]]（`nous-portal`）：Nous Research 的订阅网关。
- [[Cohere|Provider-Cohere-zh]]（`cohere`）：Cohere 原生的 Chat API v2。
- [[Ollama|Provider-Ollama-zh]]（`ollama`）：在本机运行模型，不需要密钥。
- [[CLIProxyAPI|Provider-CLIProxyAPI-zh]]（`cliproxyapi`）：本机代理，把其他工具的订阅登录变成 API。
- [[自定义提供商|Provider-Custom-zh]]（`自定名称`）：你自己的端点，支持 OpenAI 或 Anthropic 方言。

## 凭据如何工作

- `/provider` 会引导你连接一个提供商，`/auth` 管理已保存的凭据。
- `/auth key <provider>` 把 API 密钥存进系统钥匙串；`/auth login <provider>` 在支持的提供商上走浏览器登录（ChatGPT、xAI、Meta）。
- 每个提供商也会读取各自的环境变量，无界面运行时以环境变量为准。
- `/auth status` 查看已连接的内容，`/auth logout <provider>` 删除它。

## 模型列表如何工作

列表在运行时从提供商获取，而不是打包在二进制里，所以新模型不需要更新客户端就会出现。取不到列表时会给出空列表或最小列表，而不是过期数据。上下文窗口也来自同一来源，因此提供商少报了窗口，显示的也是它报的值，不做猜测。

[English|Providers]
