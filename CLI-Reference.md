# 💻 CLI Reference

```text
irisveil <company-url> [options]     Research a company and draft 3 outreach emails
irisveil serve [--port N] [--host H] Start the web app (default http://127.0.0.1:3000)
```

From a clone without `npm link`, replace `irisveil` with `npm run dev --`.

## Options

| Option | Purpose |
| :--- | :--- |
| `-t, --to <"Name, Role">` | Who the emails are for, for example `"Cristina Cordova, Chief Operating Officer"` |
| `-o, --offer <text>` | What you sell; defaults to `SENDER_OFFER` in `.env` |
| `--linkedin <file>` | Path to the recipient's LinkedIn PDF (profile → **More** → **Save to PDF**) |
| `--x <file>` | Path to a Markdown export of the recipient's X profile, made with Grok |
| `--source <url>` | Opt in to a third-party page (news, press release); repeat up to 3 times. Facts from it are labelled as reported by that site. See [External Sources](External-Sources) |
| `--out <file>` | Also save the result: `.md` for Markdown, `.json` for JSON |
| `--json` | Print the full result as JSON instead of the formatted view |
| `-q, --quiet` | Hide progress messages |
| `--claude` | Use your signed-in Claude Code CLI instead of an API key |
| `--codex` | Use your signed-in Codex CLI instead of an API key |
| `--antigravity` | Use your signed-in Antigravity CLI (`agy`) instead of an API key |
| `--grok` | Use your signed-in Grok CLI instead of an API key |
| `-p, --port <number>` | Port for `serve` (overrides `PORT`) |
| `--host <address>` | Bind address for `serve` (overrides `HOST`) |
| `-h, --help` | Show help |
| `-v, --version` | Show the version |

Use at most one of `--claude`, `--codex`, `--antigravity` and `--grok` per command.

## Examples

```sh
# Company only
irisveil linear.app

# For a named recipient, saved as Markdown
irisveil https://posthog.com --to "Cristina Cordova, Chief Operating Officer" --out posthog.md

# With the recipient's LinkedIn PDF, X export, or both
irisveil linear.app --to "Cristina Cordova" --linkedin ~/Downloads/Profile.pdf
irisveil linear.app --to "Cristina Cordova" --x ~/Downloads/cjc.md
irisveil linear.app --to "Cristina Cordova" --linkedin ~/Downloads/Profile.pdf --x ~/Downloads/cjc.md

# With a third-party article you chose (quote URLs with brackets or &)
irisveil linear.app --source 'https://en.wikipedia.org/wiki/Linear_(software)'

# Without an API key, through Claude Code
irisveil linear.app --to "Cristina Cordova" --linkedin ~/Downloads/Profile.pdf --x ~/Downloads/cjc.md --claude

# The web app
irisveil serve --port 8080
irisveil serve --claude
```

## Output and scripting

Progress goes to **stderr** and the result to **stdout**, so pipes stay clean:

```sh
irisveil acme.com --json -q | jq '.emails[0]'
```

In a terminal, IrisVeil shows a colour masthead and an animated loader. It falls back to plain text when output is piped, and respects `NO_COLOR` and `FORCE_COLOR`.

## Exit codes

| Code | Meaning |
| :---: | :--- |
| `0` | Success |
| `1` | The run failed: unreachable site, model error, nothing verifiable, or no claim survived the audit |
| `2` | Usage or configuration error |
| `130` | Cancelled with Ctrl+C |

Set `IRISVEIL_DEBUG=1` to print operator detail behind an error message.
