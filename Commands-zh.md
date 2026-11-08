# 命令

## 斜杠命令

以下是最常用的命令。在 Cairn 中输入 `/` 查看你所用版本的完整列表。

### 会话

| 命令 | 说明 |
|------|------|
| `/new` | 开始新会话 |
| `/clear` | 清空对话 |
| `/compact` | 总结对话以释放上下文 |
| `/recap` | 回顾对话但不压缩 |
| `/retry` | 出错后重试上一个请求 |
| `/copy` | 把最后一条回复复制到剪贴板 |
| `/save` | 保存当前会话 |
| `/sessions` | 列出已保存的会话 |
| `/resume` | 恢复已保存的会话 |
| `/delete` | 删除已保存的会话 |
| `/tab` | 管理会话标签页：`new`、`close`、`next`、`prev`、`rename <name>` |
| `/exit`、`/quit`、`/q` | 退出 Cairn |

### 模型和用量

| 命令 | 说明 |
|------|------|
| `/provider` | 切换提供商或管理自定义提供商 |
| `/model` | 切换模型 |
| `/effort` | 设置推理强度 |
| `/auth` | 管理凭据：`login`、`key`、`logout`、`status` |
| `/status` | 显示提供商、模型、会话和用量 |
| `/cost` | 显示 token 用量和估算费用 |
| `/limits` | 显示提供商订阅的剩余额度 |

### 执行任务

| 命令 | 说明 |
|------|------|
| `/plan` | 规划改动：`<task>`、`approve`、`revise`、`cancel`、`on`、`off` |
| `/artifact` | 显示当前计划 |
| `/goal` | 设置会话目标：`<objective>`、`status`、`replace`、`pause`、`resume`、`cancel`、`next` |
| `/loop`、`/schedule` | 定期执行提示词：`[interval] <prompt>`、`status`、`replace`、`pause`、`resume`、`cancel` |
| `/swarm` | 把工作分给并行的子智能体：`<task>`、`on`、`off` |
| `/subagent` | 列出或运行外部子智能体 |
| `/tasks` | 列出后台任务 |
| `/worktree` | 进入或退出 git 工作树：`enter <slug>`、`exit [keep\|remove]` |

### 代码审查

| 命令 | 说明 |
|------|------|
| `/review` | 审查 diff 或 GitHub 拉取请求中的缺陷和安全问题 |
| `/pr-review` | 审查拉取请求，并给出根因分析建议 |
| `/security-review` | 对分支改动进行安全审计 |
| `/simplify` | 审查并重构改动的代码，使其更简洁 |
| `/roast-me` | 对你的架构进行建设性批评 |
| `/inquisitor` | 检查主机上的后门和入侵迹象 |

### 项目和工具

| 命令 | 说明 |
|------|------|
| `/init` | 创建或更新项目的 `CAIRN.md` |
| `/reload-context` | 在下一个请求时重新加载指令和记忆 |
| `/memory` | 浏览项目记忆 |
| `/brain` | 查看会话的草稿文件和产出物 |
| `/skills` | 列出可用技能 |
| `/mcp` | 列出并开关 MCP 服务器 |
| `/tools` | 列出可用工具 |
| `/permissions` | 列出或删除已保存的批准 |
| `/failures` | 列出失败运行的日志 |

### 界面

| 命令 | 说明 |
|------|------|
| `/help` | 列出命令和快捷键 |
| `/config` | 浏览和编辑设置 |
| `/theme` | 更改配色主题 |
| `/mouse` | 切换鼠标捕获 |
| `/voice` | 切换语音输入 |
| `/sound` | 配置启动音效：`on`、`off`、`volume <0-100>` |
| `/suggestions` | 切换空闲时的提示词建议 |

## 命令行

```text
cairn [OPTIONS] [PROMPT]
cairn update [OPTIONS]
```

不带提示词时，Cairn 打开界面。带提示词时，它打开界面并把提示词作为第一条消息发送。同时带提示词和 `-p` 时，它运行一次后退出。

| 选项 | 说明 |
|------|------|
| `-p`、`--print` | 运行一次提示词，打印结果后退出 |
| `--max-turns N` | 与 `-p` 一起使用，超过 N 个智能体轮次后报错停止 |
| `--plan` | 只允许只读工具 |
| `-c`、`--continue` | 恢复当前目录中最近的会话 |
| `-r`、`--resume [ID]` | 按 ID 恢复会话，或从列表中选择；其他值用于过滤列表 |
| `--fork-session` | 与 `--continue` 或 `--resume` 一起使用，分叉出一个新会话 |
| `--sessions`、`--list` | 列出当前目录已保存的会话后退出 |
| `--effort LEVEL` | 设置推理强度（模型支持时） |
| `--worktree SLUG` | 在名为 SLUG 的 git 工作树中启动会话 |
| `--dangerously-skip-permissions` | 自动批准所有工具调用。仅在你接受风险时使用 |
| `--no-auto-update` | 关闭后台更新检查 |
| `-h`、`--help` | 打印帮助后退出 |
| `-v`、`--version` | 打印版本后退出 |

### `cairn update`

| 选项 | 说明 |
|------|------|
| `-c`、`--check` | 检查更新但不安装 |
| `-f`、`--force` | 重新安装最新版本，即使已是最新 |
| `--json` | 以 JSON 输出更新状态 |
| `-h`、`--help` | 打印帮助 |

---

下一篇：[[配置|Configuration-zh]]
