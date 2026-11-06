# Configuration

The easiest way to change settings is `/config` inside Cairn. Some settings take effect only after a restart; `/config` tells you which.

## Config files

| File | Scope |
|------|-------|
| `~/.cairn/config.json` | Your settings, for every project |
| `.cairn/config.json` | Project preferences; only loaded in a trusted workspace |

On Windows, `~` is your user profile folder (`%USERPROFILE%`).

### Common settings

```json
{
  "default_provider": "anthropic",
  "default_model": "your-model-id",
  "default_effort": "high",
  "theme": "cairn",
  "approval_mode": "interactive"
}
```

`approval_mode` sets how new sessions start: `interactive`, `plan`, or `auto`.

## Trusted workspaces

Files in a repository could try to influence Cairn, so project-level instructions and project config load only from workspaces you've marked as trusted.

To trust a project, add its full path under **Trusted workspaces** in `/config`, or edit `~/.cairn/config.json`, and then restart Cairn:

```json
{
  "trusted_workspaces": ["/home/you/projects/my-app"]
}
```

Only trust projects whose contents you trust.

## Instructions

Instruction files tell Cairn about your preferences and your project.

| File | Applies to |
|------|-----------|
| `~/.cairn/CAIRN.md` | All your projects |
| `~/.cairn/rules/` | All your projects |
| `CAIRN.md` in the project | This project (trusted workspaces only) |

`/init` creates the project's `CAIRN.md`. If a directory has no `CAIRN.md`, Cairn uses `AGENTS.md` or `CLAUDE.md` instead. After editing an instruction file mid-session, run `/reload-context`.

## Permissions

Set rules for each tool under `permissions` in `~/.cairn/config.json`:

```json
{
  "permissions": {
    "auto_allow": ["read_file"],
    "ask": ["shell"],
    "deny": ["file_write"]
  }
}
```

| Rule | Effect |
|------|--------|
| `auto_allow` | Run without asking |
| `ask` | Ask each time |
| `deny` | Never run |

Run `/tools` to see tool names and `/permissions` to manage saved approvals.

## MCP servers

Add [Model Context Protocol](https://modelcontextprotocol.io) servers under `mcp.servers` in `~/.cairn/config.json`:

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

Use `/mcp` to check their status and turn them on or off.

## Skills

A skill is a set of instructions Cairn can load when it's relevant. Each one is a `SKILL.md` file in its own folder:

```text
~/.cairn/skills/<name>/SKILL.md       # available in all projects
.cairn/skills/<name>/SKILL.md         # available in this project
```

Start the file with a name and a description, which Cairn uses to decide when the skill applies:

```markdown
---
name: release-notes
description: Write release notes from recent commits. Use when asked to prepare a release.
---

Your instructions go here.
```

Run `/skills` to see which skills are available.

## Environment variables

| Variable | Effect |
|----------|--------|
| `CAIRN_PROVIDER` | Override the default provider |
| `CAIRN_MODEL` | Override the default model |
| `CAIRN_NO_AUTO_UPDATE` | Disable the background update check |
| `CAIRN_SKILLS_DIR` | Use a different skills folder |
| `CAIRN_REDUCED_MOTION=1` | Turn off the welcome screen animation |
| `CAIRN_IMAGE_PREVIEW=0` | Turn off image thumbnails |
| `CAIRN_SOUND=0` | Mute sounds |

API key variables are listed in [[Getting Started]].
