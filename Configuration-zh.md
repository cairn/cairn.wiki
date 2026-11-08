# 配置

修改设置最简单的方式是在 Cairn 中运行 `/config`。有些设置需要重启后才生效，`/config` 会告诉你是哪些。

## 配置文件

| 文件 | 作用范围 |
|------|----------|
| `~/.cairn/config.json` | 你的个人设置，适用于所有项目 |
| `.cairn/config.json` | 项目偏好；只在受信任的工作区中加载 |

在 Windows 上，`~` 指你的用户目录（`%USERPROFILE%`）。

### 常用设置

```json
{
  "default_provider": "anthropic",
  "default_model": "your-model-id",
  "default_effort": "high",
  "theme": "cairn",
  "approval_mode": "interactive"
}
```

`approval_mode` 决定新会话的启动方式：`interactive`、`plan` 或 `auto`。

## 受信任的工作区

仓库中的文件可能试图影响 Cairn 的行为，因此项目级指令和项目配置只从你标记为受信任的工作区加载。

要信任一个项目，在 `/config` 的 **Trusted workspaces** 中添加它的完整路径，或编辑 `~/.cairn/config.json`，然后重启 Cairn：

```json
{
  "trusted_workspaces": ["/home/you/projects/my-app"]
}
```

只信任你信得过其内容的项目。

## 指令文件

指令文件告诉 Cairn 你的偏好和项目信息。

| 文件 | 适用范围 |
|------|----------|
| `~/.cairn/CAIRN.md` | 你的所有项目 |
| `~/.cairn/rules/` | 你的所有项目 |
| 项目中的 `CAIRN.md` | 当前项目（仅限受信任的工作区） |

`/init` 会创建项目的 `CAIRN.md`。如果目录中没有 `CAIRN.md`，Cairn 会改用 `AGENTS.md` 或 `CLAUDE.md`。在会话中途编辑指令文件后，运行 `/reload-context`。

## 权限

在 `~/.cairn/config.json` 的 `permissions` 下为每个工具设置规则：

```json
{
  "permissions": {
    "auto_allow": ["read_file"],
    "ask": ["shell"],
    "deny": ["file_write"]
  }
}
```

| 规则 | 效果 |
|------|------|
| `auto_allow` | 直接运行，不询问 |
| `ask` | 每次都询问 |
| `deny` | 从不运行 |

运行 `/tools` 查看工具名称，运行 `/permissions` 管理已保存的批准。

## MCP 服务器

在 `~/.cairn/config.json` 的 `mcp.servers` 下添加 [Model Context Protocol](https://modelcontextprotocol.io) 服务器：

```json
{
  "mcp": {
    "servers": {
      "local-example": {
        "command": "npx",
        "args": ["-y", "your-mcp-server"],
        "env": { "EXAMPLE_TOKEN": "..." }
      },
      "remote-example": {
        "url": "https://example.com/mcp"
      }
    }
  }
}
```

用 `/mcp` 查看它们的状态并开启或关闭。

## 技能

技能是一组指令，Cairn 会在相关时加载它。每个技能是单独文件夹中的一个 `SKILL.md` 文件：

```text
~/.cairn/skills/<name>/SKILL.md       # 所有项目可用
.cairn/skills/<name>/SKILL.md         # 当前项目可用
```

文件开头写上名称和描述，Cairn 根据它们判断何时使用该技能：

```markdown
---
name: release-notes
description: Write release notes from recent commits. Use when asked to prepare a release.
---

在这里写你的指令。
```

运行 `/skills` 查看可用的技能。

## 环境变量

| 变量 | 效果 |
|------|------|
| `CAIRN_PROVIDER` | 覆盖默认提供商 |
| `CAIRN_MODEL` | 覆盖默认模型 |
| `CAIRN_NO_AUTO_UPDATE` | 关闭后台更新检查 |
| `CAIRN_SKILLS_DIR` | 使用其他技能文件夹 |
| `CAIRN_REDUCED_MOTION=1` | 关闭欢迎界面动画 |
| `CAIRN_IMAGE_PREVIEW=0` | 关闭图片缩略图 |
| `CAIRN_SOUND=0` | 静音 |

API 密钥相关的环境变量见[[入门|Getting-Started-zh]]。
