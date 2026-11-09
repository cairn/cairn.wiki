# CLIProxyAPI

`cliproxyapi` 连接本机的 CLIProxyAPI，它把其他命令行工具的订阅登录转换成 OpenAI 兼容接口。

## 连接

- 先运行代理，再用 `/provider` 选择 CLIProxyAPI，或设置 `CAIRN_PROVIDER=cliproxyapi`。
- 基地址：`http://127.0.0.1:8317/v1`，可用 `CLIPROXY_BASE_URL` 覆盖。密钥 `CLIPROXY_API_KEY` 可选，无密钥的代理也能用。

## 模型

模型就是代理提供的内容，取决于它接入了哪些订阅。

## 说明

- 背后可以是 Claude Code、Codex、Gemini 或 Grok 的登录。
- Muse Spark 的 id 走 `/v1/responses`，因为代理的 chat 转换会丢掉加密推理。
- 只有在配置了密钥时才发送鉴权头。

[返回提供商列表|Providers-zh]
