# 🤖 Local AI CLIs

Already pay for an AI coding assistant? IrisVeil can send its prompts through it, so you need no API key at all.

| Flag | Tool | Command IrisVeil runs |
| :--- | :--- | :--- |
| `--claude` | [Claude Code](https://docs.claude.com/en/docs/claude-code) | `claude -p` |
| `--codex` | [Codex CLI](https://github.com/openai/codex) | `codex exec` |
| `--antigravity` | Antigravity CLI | `agy -p` |
| `--grok` | Grok CLI | `grok -p` |

## Use it

Install the tool, sign in once by running it, then add its flag:

```sh
irisveil linear.app --to "Cristina Cordova, Chief Operating Officer" \
  --linkedin ~/Downloads/Profile.pdf --x ~/Downloads/cjc.md --claude

irisveil serve --claude    # the web app, answered by Claude Code
```

With a flag, `.env` needs no `LLM_PROVIDER` or `LLM_API_KEY`. Without one, IrisVeil uses the provider in `.env`, and stops with a clear message if no key is set.

## How it stays safe

- Each model call is **one headless, single-turn run** of the CLI, started in an **empty temporary folder** that is deleted afterwards.
- Tools and web search are **turned off** where the CLI allows it, and Codex runs in a **read-only sandbox**.
- IrisVeil checks the answer exactly as it checks an API response: schema validation, quote verification and email rules all still apply.

## Good to know

| | |
| :--- | :--- |
| **Speed** | A CLI starts an agent for every call, so a run takes about a minute. Timeouts rise automatically to `LLM_TIMEOUT_SECONDS=240` and `RUN_TIMEOUT_SECONDS=600`. |
| **Cost** | Usage counts against your CLI's plan, not an API bill. |
| **Hosting** | `irisveil serve --claude` works only where that CLI is installed and signed in, so it's for running the web app on your own machine. |
| **Errors** | A missing command, a CLI that isn't signed in, and a timeout each produce a specific message. |
