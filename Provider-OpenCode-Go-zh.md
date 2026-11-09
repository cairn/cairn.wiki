# OpenCode Go

`opencode-go` 使用 OpenCode 的 Zen 网关，以 `vendor/model` id 转售多家模型。

## 连接

- 运行 `/provider` 选择 OpenCode Go，或设置 `CAIRN_PROVIDER=opencode-go`。
- API 密钥：`OPENCODE_GO_API_KEY`（或 OpenCode CLI 使用的 `OPENCODE_API_KEY`），或 `/auth key opencode-go`。

## 模型

默认模型是 `deepseek-v4.1-flash`。

## 说明

- 付费 id 走 `/zen/go/v1`，多数免费 id 在普通 `/zen/v1` 网关上。
- 哪个网关服务某个 id 由目录决定，而不是看名字里有没有 free：同一个模型在两个网关上的 id 不同。
- `:free` 或 `-free` 后缀是真实 id 的一部分，不会被去掉。

[返回提供商列表|Providers-zh]
