# 入门

## 1. 在项目中启动 Cairn

```sh
cd path/to/your/project
cairn
```

## 2. 连接提供商

输入 `/provider`，从列表中选择一个。如果需要凭据，Cairn 会提示你输入。然后用 `/model` 选择模型。

也可以用 `/auth` 登录：

```text
/auth login <provider>    通过浏览器登录（chatgpt、x-si）
/auth key <provider>      输入 API 密钥
/auth status              查看登录状态
/auth logout <provider>   删除已保存的凭据
```

或者在启动 Cairn 之前，在环境变量中设置 API 密钥：

| 提供商 | 环境变量 |
|--------|----------|
| Anthropic | `ANTHROPIC_API_KEY` |
| OpenAI | `OPENAI_API_KEY` |
| OpenRouter | `OPENROUTER_API_KEY` |
| xAI | `XAI_API_KEY` |

要使用你自己的 OpenAI 兼容或 Anthropic 兼容端点，在 `/provider` 中添加。

## 3. 给它一个任务

用自然语言描述你想做的事：

```text
找出登录测试失败的原因并修复。
```

Cairn 会读取文件、修改代码、运行命令，直到任务完成。运行需要批准的工具之前，它会先询问你。你可以随时按 `Ctrl+C` 或 `Esc` 打断它。

## 4. 设置项目指令（可选）

运行 `/init` 创建一个描述项目的 `CAIRN.md` 文件。指令文件的加载方式见[[配置|Configuration-zh]]。

## 5. 继续之前的工作

退出时，Cairn 会打印恢复已保存会话的命令：

```sh
cairn --resume <session-id>
```

其他回到之前工作的方式：

```sh
cairn --continue    # 恢复当前目录中最近的会话
cairn --resume      # 从列表中选择
```

## 不使用界面运行

在脚本和管道中使用 `-p`。Cairn 会运行一次提示词，打印结果后退出：

```sh
cairn -p "列出这个项目中的所有文件"
cat prompt.txt | cairn -p
```

只有在没有通过参数传入提示词时，Cairn 才会从标准输入读取。如果两者都提供，它会忽略管道输入。

---

下一篇：[[使用 Cairn|Using-Cairn-zh]]
