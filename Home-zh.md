# Cairn Code

Cairn Code 是一个在终端中运行的编程智能体。用自然语言描述任务，它会阅读你的代码、修改文件、运行命令来完成任务，并在过程中征求你的批准。

它支持 macOS、Linux 和 Windows，可以接入多个大模型提供商，包括 Anthropic、OpenAI、OpenRouter、xAI，以及通过 Ollama 运行的本地模型。

## 快速开始

```sh
curl -fsSL https://raw.githubusercontent.com/cairn/cairn/main/install.sh | sh
cd path/to/your/project
cairn
```

Windows 的 PowerShell 安装命令见 [[安装|Installation-zh]]。Cairn 启动后，输入 `/provider` 连接一个提供商，然后描述你的任务。

## 文档

- **[[安装|Installation-zh]]**：安装和更新 Cairn
- **[[入门|Getting-Started-zh]]**：连接提供商，运行第一个任务
- **[[使用 Cairn|Using-Cairn-zh]]**：快捷键、工具批准、计划模式、目标和工作树
- **[[命令|Commands-zh]]**：斜杠命令和命令行选项
- **[[配置|Configuration-zh]]**：设置、受信任工作区、指令文件、权限、MCP 和技能

## 获取帮助

- 在 Cairn 中运行 `/help`。
- 查看[更新日志](https://github.com/cairn/cairn/blob/main/CHANGELOG.md)了解新功能。
- [提交 issue](https://github.com/cairn/cairn/issues) 报告问题或提出功能需求。

## 许可

Cairn Code 是专有软件。条款见 [LICENSE](https://github.com/cairn/cairn/blob/main/LICENSE)。

---

[English](Home)
