# Commands

## Slash commands

These are the most common commands. Type `/` in Cairn to see the full list for your version.

### Session

| Command | Description |
|---------|-------------|
| `/new` | Start a new session |
| `/clear` | Clear the conversation |
| `/compact` | Summarize the conversation to free up context |
| `/recap` | Recap the conversation without compacting it |
| `/retry` | Retry the last request after an error |
| `/copy` | Copy the last reply to the clipboard |
| `/save` | Save the current session |
| `/sessions` | List saved sessions |
| `/resume` | Resume a saved session |
| `/delete` | Delete a saved session |
| `/tab` | Manage session tabs: `new`, `close`, `next`, `prev`, `rename <name>` |
| `/exit`, `/quit`, `/q` | Exit Cairn |

### Models and usage

| Command | Description |
|---------|-------------|
| `/provider` | Switch provider or manage custom providers |
| `/model` | Switch model |
| `/effort` | Set reasoning effort |
| `/auth` | Manage credentials: `login`, `key`, `logout`, `status` |
| `/status` | Show provider, model, session, and usage |
| `/cost` | Show token usage and estimated cost |
| `/limits` | Show remaining quota for your provider subscriptions |

### Working on tasks

| Command | Description |
|---------|-------------|
| `/plan` | Plan a change: `<task>`, `approve`, `revise`, `cancel`, `on`, `off` |
| `/artifact` | Show the current plan |
| `/goal` | Set a session goal: `<objective>`, `status`, `replace`, `pause`, `resume`, `cancel`, `next` |
| `/loop`, `/schedule` | Run a recurring prompt: `[interval] <prompt>`, `status`, `replace`, `pause`, `resume`, `cancel` |
| `/swarm` | Split work across parallel subagents: `<task>`, `on`, `off` |
| `/subagent` | List or run an external subagent |
| `/tasks` | List background tasks |
| `/worktree` | Enter or exit a git worktree: `enter <slug>`, `exit [keep\|remove]` |

### Code review

| Command | Description |
|---------|-------------|
| `/review` | Review a diff or GitHub pull request for bugs and security issues |
| `/pr-review` | Review a pull request, with root-cause guidance |
| `/security-review` | Run a security audit on branch changes |
| `/simplify` | Review and refactor changed code for simplicity |
| `/roast-me` | Start a constructive critique of your architecture |
| `/inquisitor` | Audit your host for backdoors and signs of compromise |

### Project and tools

| Command | Description |
|---------|-------------|
| `/init` | Write or update the project's `CAIRN.md` |
| `/reload-context` | Reload instructions and memory on the next request |
| `/memory` | Browse project memory |
| `/brain` | Inspect the session's scratch files and artifacts |
| `/skills` | List available skills |
| `/mcp` | List and toggle MCP servers |
| `/tools` | List the available tools |
| `/permissions` | List or remove saved approvals |
| `/failures` | List logs from failed runs |

### Interface

| Command | Description |
|---------|-------------|
| `/help` | List commands and shortcuts |
| `/config` | Browse and edit settings |
| `/theme` | Change the color theme |
| `/mouse` | Toggle mouse capture |
| `/voice` | Toggle voice dictation |
| `/sound` | Configure the startup sound: `on`, `off`, `volume <0-100>` |
| `/suggestions` | Toggle idle prompt suggestions |

## Command line

```text
cairn [OPTIONS] [PROMPT]
cairn update [OPTIONS]
```

With no prompt, Cairn opens the interface. With a prompt, it opens the interface and sends the prompt as your first message. With a prompt and `-p`, it runs once and exits.

| Option | Description |
|--------|-------------|
| `-p`, `--print` | Run the prompt once, print the result, and exit |
| `--max-turns N` | With `-p`, stop with an error after N agent turns |
| `--plan` | Allow read-only tools only |
| `-c`, `--continue` | Resume the most recent session in this directory |
| `-r`, `--resume [ID]` | Resume a session by ID, or choose from a list; any other value filters the list |
| `--fork-session` | With `--continue` or `--resume`, branch into a new session |
| `--sessions`, `--list` | List saved sessions for this directory and exit |
| `--effort LEVEL` | Set reasoning effort, where the model supports it |
| `--worktree SLUG` | Start the session in a git worktree named SLUG |
| `--dangerously-skip-permissions` | Approve every tool call automatically. Only use this if you accept the risk |
| `--no-auto-update` | Disable the background update check |
| `-h`, `--help` | Print help and exit |
| `-v`, `--version` | Print the version and exit |

### `cairn update`

| Option | Description |
|--------|-------------|
| `-c`, `--check` | Check for updates without installing |
| `-f`, `--force` | Reinstall the latest version, even if up to date |
| `--json` | Output update status as JSON |
| `-h`, `--help` | Print help |
