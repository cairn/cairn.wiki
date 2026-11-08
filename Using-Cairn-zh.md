# 使用 Cairn

## 键盘快捷键

在 Cairn 中运行 `/help`，查看你所用版本的快捷键。

### 输入

| 按键 | 操作 |
|------|------|
| `Enter` | 发送消息 |
| `Shift+Enter` 或 `Ctrl+J` | 换行 |
| `Ctrl+Enter`（macOS 上为 `Cmd+Enter`） | 立即发送排队的提示词，打断当前轮次 |
| `/` | 打开命令列表 |
| `Tab` 或 `→` | 接受建议或补全 |
| `Up` / `Down` | 移动光标，或浏览提示词历史 |
| `Ctrl+P` / `Ctrl+N` | 历史中的上一条 / 下一条提示词 |

### 浏览

| 按键 | 操作 |
|------|------|
| `PgUp` / `PgDn` | 滚动一页 |
| `Ctrl+U` / `Ctrl+D` | 滚动半页 |
| `Ctrl+Home` / `Ctrl+End` | 跳到顶部 / 底部 |
| 鼠标滚轮 | 滚动对话 |

### 控制轮次

| 按键 | 操作 |
|------|------|
| `Ctrl+C` | 打断；空闲时再按一次退出 |
| `Esc` | 取消当前轮次，或关闭选择器 |
| `Shift+Tab` | 切换计划模式 |
| `Ctrl+T` | 切换思考强度 |
| `Ctrl+O` | 切换详细输出（思考过程和工具详情） |
| `Ctrl+B` | 把正在运行的命令移到后台 |
| `Ctrl+E` | 显示或折叠任务列表 |
| `Ctrl+Y` | 复制最后一条回复 |
| `F12` | 显示运行时诊断信息 |

## 排队发送消息

Cairn 工作时你可以继续输入。按 `Enter` 把消息加入队列，当前轮次结束后会自动发送。一次只能排队一条消息。要编辑它，在空的输入框中按 `Up`。

## 粘贴图片

Linux 上按 `Ctrl+V`，macOS 上按 `Cmd+V`，Windows 上按 `Alt+V`。如果模型支持图片输入，每条消息最多可以附加四张图片。每张图片显示为一个标签，例如 `[Image #1 png 1024x768]`；删除标签即可移除图片。

## 批准工具

当 Cairn 想使用需要批准的工具时，它会显示将要执行的操作，并等待你的决定。用 `/permissions` 查看或删除已保存的批准，也可以在[[配置|Configuration-zh]]中预先设置规则。

## 计划模式

计划模式下，Cairn 只能使用只读工具，你可以探索代码或设计改动而不会修改文件。用 `Shift+Tab` 切换，或用 `cairn --plan` 以计划模式启动。

让 Cairn 在修改任何内容之前先起草计划供你审阅：

```text
/plan 为 API 添加限流
/plan approve
```

## 目标和循环

用 `/goal` 给 Cairn 设定一个在整个会话中持续有效的目标：

```text
/goal 让测试套件全部通过
/goal status
```

用 `/loop` 按时间间隔重复执行提示词（`s`、`m`、`h` 或 `d`）。省略间隔则由 Cairn 自行决定节奏：

```text
/loop 10m 检查构建是否完成
/loop cancel
```

两者都支持 `pause` 和 `resume`。

## 工作树

在单独的 git 工作树中工作，主检出目录保持不变：

```sh
cairn --worktree my-feature
```

在会话中，使用 `/worktree enter <slug>` 和 `/worktree exit`。

---

下一篇：[[命令|Commands-zh]]
