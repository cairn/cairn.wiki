# 安装

Cairn Code 支持 macOS、Linux 和 Windows。

## 安装

**macOS 和 Linux**

```sh
curl -fsSL https://raw.githubusercontent.com/cairn/cairn/main/install.sh | sh
```

**Windows（PowerShell）**

```powershell
irm https://raw.githubusercontent.com/cairn/cairn/main/install.ps1 | iex
```

检查是否安装成功：

```sh
cairn --version
```

## 手动下载

每个 [Release](https://github.com/cairn/cairn/releases) 都附带了二进制文件：

| 平台 | 文件 |
|------|------|
| macOS（Apple Silicon） | `cairn-code-macos-aarch64` |
| macOS（Intel） | `cairn-code-macos-x86_64` |
| Linux（x86_64） | `cairn-code-linux-x86_64` |
| Linux（ARM64） | `cairn-code-linux-aarch64` |
| Windows（x86_64） | `cairn-code-windows-x86_64.exe` |

用同一个 Release 中的 `sha256sum.txt` 校验下载的文件。然后把二进制文件重命名为 `cairn`（Windows 上为 `cairn.exe`），在 macOS 和 Linux 上为它添加可执行权限，并放到 `PATH` 中的某个目录。

## 更新

```sh
cairn update            # 安装最新版本
cairn update --check    # 只检查是否有更新，不安装
cairn update --force    # 重新安装最新版本
```

Cairn 启动时也会在后台检查更新。要关闭这个检查，传入 `--no-auto-update` 或设置 `CAIRN_NO_AUTO_UPDATE`。

---

下一篇：[[入门|Getting-Started-zh]]
