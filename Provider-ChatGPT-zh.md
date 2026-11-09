# ChatGPT

`chatgpt` 通过 Responses API 使用 ChatGPT 订阅，需要 OAuth 登录；普通 OpenAI API 密钥无法认证。

## 连接

- 运行 `/provider` 选择 ChatGPT，或 `/auth login chatgpt`。
- 无界面场景下会读取 `OPENAI_CODEX_ACCESS_TOKEN` 和 `OPENAI_CODEX_ACCOUNT_ID`。

## 模型

可用的模型由订阅决定，用 `/model` 选择。

## 说明

- 网页搜索在服务端执行。
- 推理项会跨轮回传，压缩后提供商状态仍保留。
- 计费走订阅配额，不按 token 计价。

[返回提供商列表|Providers-zh]
