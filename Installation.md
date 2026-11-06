# Installation

Cairn Code runs on macOS, Linux, and Windows.

## Install

**macOS and Linux**

```sh
curl -fsSL https://raw.githubusercontent.com/cairn/cairn/main/install.sh | sh
```

**Windows (PowerShell)**

```powershell
irm https://raw.githubusercontent.com/cairn/cairn/main/install.ps1 | iex
```

Check that it worked:

```sh
cairn --version
```

## Manual download

Binaries are attached to each [release](https://github.com/cairn/cairn/releases):

| Platform | File |
|----------|------|
| macOS (Apple Silicon) | `cairn-code-macos-aarch64` |
| macOS (Intel) | `cairn-code-macos-x86_64` |
| Linux (x86_64) | `cairn-code-linux-x86_64` |
| Linux (ARM64) | `cairn-code-linux-aarch64` |
| Windows (x86_64) | `cairn-code-windows-x86_64.exe` |

Verify your download against the `sha256sum.txt` file in the same release. Then rename the binary to `cairn` (`cairn.exe` on Windows), make it executable on macOS and Linux, and put it somewhere on your `PATH`.

## Update

```sh
cairn update            # install the latest release
cairn update --check    # see if an update is available, without installing it
cairn update --force    # reinstall the latest release
```

Cairn also checks for updates in the background when it starts. To turn that off, pass `--no-auto-update` or set `CAIRN_NO_AUTO_UPDATE`.

---

Next: [[Getting Started]]
