# Ollama

`ollama` 通过本机的 Ollama 运行模型。

## 连接

- 先启动 Ollama，再运行 `/provider` 选择 Ollama，或设置 `CAIRN_PROVIDER=ollama`。
- 不需要 API 密钥。守护进程不在 `http://127.0.0.1:11434` 时设置 `OLLAMA_HOST`。

## 模型

id 是本机 tag，因此 `llama3.2:3b` 是 tag，不是 checkpoint 标签。用 `/model` 选择。

## 说明

- 没有服务端网页搜索；需要搜索请配置 SearXNG 实例。
- 上下文窗口以守护进程报告的为准；小的本地模型默认被选择器隐藏，按 Ctrl+S 显示。
- 一切都留在本机，这正是它的意义。

[返回提供商列表|Providers-zh]
