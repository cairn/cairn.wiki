# xAI

`x-si` 通过 xAI 的 Responses API 调用 Grok 模型。

## 连接

- 运行 `/provider` 选择 xAI，或设置 `CAIRN_PROVIDER=x-si`。
- 凭据：`XAI_API_KEY`，或用 `/auth login x-si` 走订阅登录。

## 模型

用 `/model` 选择 Grok 模型。

## 说明

- 网页搜索在服务端执行。
- 支持图片输入。
- 提供商 id 是 `x-si`，配置文件和 `CAIRN_PROVIDER` 都用它。

[返回提供商列表|Providers-zh]
