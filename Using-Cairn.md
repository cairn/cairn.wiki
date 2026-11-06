# Using Cairn

## Keyboard shortcuts

Run `/help` inside Cairn to see the shortcuts for your version.

### Composing

| Key | Action |
|-----|--------|
| `Enter` | Send message |
| `Shift+Enter` or `Ctrl+J` | New line |
| `Ctrl+Enter` (`Cmd+Enter` on macOS) | Send a queued prompt now, interrupting the current turn |
| `/` | Open the command list |
| `Tab` or `→` | Accept a suggestion or completion |
| `Up` / `Down` | Move the caret, or browse prompt history |
| `Ctrl+P` / `Ctrl+N` | Previous / next prompt in history |

### Navigating

| Key | Action |
|-----|--------|
| `PgUp` / `PgDn` | Scroll a page |
| `Ctrl+U` / `Ctrl+D` | Scroll half a page |
| `Ctrl+Home` / `Ctrl+End` | Jump to the top / bottom |
| Mouse wheel | Scroll the conversation |

### Controlling a turn

| Key | Action |
|-----|--------|
| `Ctrl+C` | Interrupt; press again when idle to exit |
| `Esc` | Cancel the current turn, or close a picker |
| `Shift+Tab` | Toggle plan mode |
| `Ctrl+T` | Cycle thinking effort |
| `Ctrl+O` | Toggle verbose output (thinking and tool details) |
| `Ctrl+B` | Move the running command to the background |
| `Ctrl+E` | Show or collapse the task list |
| `Ctrl+Y` | Copy the last reply |
| `F12` | Show runtime diagnostics |

## Queuing a message

You can keep typing while Cairn works. Press `Enter` to queue your message, and it sends when the current turn ends. Only one message can be queued at a time. To edit it, press `Up` in an empty composer.

## Pasting images

Paste with `Ctrl+V` on Linux, `Cmd+V` on macOS, or `Alt+V` on Windows. You can attach up to four images to a message, if your model supports image input. Each one appears as a chip such as `[Image #1 png 1024x768]`; delete the chip to remove the image.

## Approving tools

When Cairn wants to use a tool that needs approval, it shows you what it's about to do and waits for your decision. You can review or remove saved approvals with `/permissions`, and set rules in advance in [[Configuration]].

## Plan mode

Plan mode limits Cairn to read-only tools, so you can explore or design a change without touching your files. Toggle it with `Shift+Tab`, or start in it with `cairn --plan`.

To have Cairn draft a plan for your review before it changes anything:

```text
/plan add rate limiting to the API
/plan approve
```

## Goals and loops

Use `/goal` to give Cairn an objective that lasts across the session:

```text
/goal get the test suite passing
/goal status
```

Use `/loop` to repeat a prompt on an interval (`s`, `m`, `h`, or `d`). Leave out the interval to let Cairn set its own pace:

```text
/loop 10m check whether the build has finished
/loop cancel
```

Both also accept `pause` and `resume`.

## Worktrees

To work in a separate git worktree, so that your main checkout stays untouched:

```sh
cairn --worktree my-feature
```

Inside a session, use `/worktree enter <slug>` and `/worktree exit`.

---

Next: [[Commands]]
