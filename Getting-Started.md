# Getting Started

## 1. Start Cairn in your project

```sh
cd path/to/your/project
cairn
```

## 2. Connect a provider

Type `/provider` and pick one from the list. Cairn asks for credentials if it needs them. Then use `/model` to choose a model.

You can also sign in with `/auth`:

```text
/auth login <provider>    Sign in through your browser (chatgpt, x-si)
/auth key <provider>      Enter an API key
/auth status              Show your sign-in status
/auth logout <provider>   Remove saved credentials
```

Or set an API key in your environment before starting Cairn:

| Provider | Variable |
|----------|----------|
| Anthropic | `ANTHROPIC_API_KEY` |
| OpenAI | `OPENAI_API_KEY` |
| OpenRouter | `OPENROUTER_API_KEY` |
| xAI | `XAI_API_KEY` |

To use your own OpenAI-compatible or Anthropic-compatible endpoint, add it from `/provider`.

## 3. Give it a task

Describe what you want in plain language:

```text
Find out why the login test is failing and fix it.
```

Cairn reads files, edits code, and runs commands until the task is done. It asks before running tools that need your approval, and you can interrupt it at any time with `Ctrl+C` or `Esc`.

## 4. Set up project instructions (optional)

Run `/init` to create a `CAIRN.md` file describing your project. See [[Configuration]] for how instruction files load.

## 5. Pick up where you left off

When you exit, Cairn prints the command to resume a saved session:

```sh
cairn --resume <session-id>
```

Other ways to get back to earlier work:

```sh
cairn --continue    # resume the most recent session in this directory
cairn --resume      # choose from a list
```

## Run without the interface

Use `-p` for scripts and pipelines. Cairn runs the prompt once, prints the result, and exits:

```sh
cairn -p "list all files in this project"
cat prompt.txt | cairn -p
```

Cairn reads the prompt from standard input only when you don't pass one as an argument. If you pass both, it ignores the piped input.

---

Next: [[Using Cairn]]
