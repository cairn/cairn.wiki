# OpenGateway

`opengateway` 使用 GitLawb OpenGateway 的路由，一个 OpenAI 兼容端点，以 `vendor/model` id 提供多家上游模型。

## 连接

- 运行 `/provider` 选择 OpenGateway，或设置 `CAIRN_PROVIDER=opengateway`。
- API 密钥：`GITLAWB_OPENGATEWAY_API_KEY`（或 `OPENGATEWAY_API_KEY`），或 `/auth key opengateway`。

## 模型

目录来自网关自己的 `GET https://opengateway.gitlawb.com/v1/models`，缓存五分钟。id 保留厂商前缀，免费变体以 `:free` 结尾。

## 说明

- 网关提供了 `auto` 路由，会挑最便宜的可用模型并按该模型的费率计费。Cairn 不提供这个选项：用它跑会话无法说清实际在运行哪个模型。
- 上下文窗口完全以网关公布的值为准，有时小于模型本身的窗口；网关没给就是未知。
- 目录取不到时，只提供 `mimo-v2.5-pro`。
- 条目里不声明图片和工具支持，所以除 id 之外不做推断。

[返回提供商列表|Providers-zh]
