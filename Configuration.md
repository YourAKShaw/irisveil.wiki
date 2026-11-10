# ⚙️ Configuration

All settings are environment variables, read from `.env` in the working directory or from your shell, which wins. Every problem is reported at once on startup. Start from [`.env.example`](https://github.com/YourAKShaw/irisveil/blob/main/.env.example).

## 🧠 Model

| Variable | Default | Purpose |
| :--- | :--- | :--- |
| `LLM_PROVIDER` | `groq` | `groq`, `gemini`, `openrouter`, `ollama`, `openai` or `custom` |
| `LLM_API_KEY` | none | Required except for `ollama` and `custom`, or with `--claude`, `--codex`, `--antigravity` or `--grok` |
| `LLM_MODEL` | per provider | `openai/gpt-oss-120b` on Groq, `gemini-3.8-flash` on Gemini; required for the others |
| `LLM_BASE_URL` | per provider | Override the endpoint; required for `custom` |
| `LLM_JSON_MODE` | `json_object` | `off` disables JSON mode; IrisVeil also falls back automatically |
| `LLM_REASONING_EFFORT` | `low` (Groq, Gemini) | `off`, or `none` / `minimal` / `low` / `medium` / `high` |
| `LLM_TEMPERATURE` | provider default | 0 to 2 |
| `LLM_TIMEOUT_SECONDS` | `45` (`240` with a CLI flag) | Per model call, up to 600 |

## ✍️ Sender

| Variable | Purpose |
| :--- | :--- |
| `SENDER_NAME` | Your name, signed on every draft |
| `SENDER_COMPANY` | Your company, signed on every draft |
| `SENDER_OFFER` | What you sell, up to 500 characters; used to pick relevant facts |

## 🌍 Fetching

| Variable | Default | Purpose |
| :--- | :--- | :--- |
| `FETCH_MAX_PAGES` | `4` | Pages read per run, 1 to 6 |
| `FETCH_TIMEOUT_SECONDS` | `8` | Per page |
| `EXTERNAL_SOURCE_CHARS` | `4000` | Characters shared by all opt-in [external sources](External-Sources) in a run, 500 to 12,000; separate from the ~9,000 for the company site |
| `IRISVEIL_ALLOW_PRIVATE_HOSTS` | `false` | **Tests only.** Turns SSRF protection off |

## 🖥️ Web server

| Variable | Default | Purpose |
| :--- | :--- | :--- |
| `HOST`, `PORT` | `127.0.0.1`, `3000` | Bind address; use `HOST=0.0.0.0` in containers and on hosts |
| `IRISVEIL_LOG_FORMAT` | auto | `pretty` in a terminal, `json` when piped or deployed; set either to force it |
| `TRUST_PROXY_HOPS` | `0` | Reverse proxies in front of the app, for client IPs (Render: `1`) |
| `RATE_LIMIT_PER_IP`, `RATE_LIMIT_WINDOW_MINUTES` | `5`, `10` | Runs per client IP per window |
| `DAILY_RUN_LIMIT` | `25` | Fresh runs per UTC day |
| `MAX_CONCURRENT_RUNS` | `2` | Runs in flight at once |
| `CACHE_TTL_MINUTES` | `360` | Identical inputs are served from memory; `0` disables |
| `IRISVEIL_SOURCE_URL` | the IrisVeil repository | Source code link in the footer; required to point at your source if you host a modified version |
| `RUN_TIMEOUT_SECONDS` | `90` (`600` with a CLI flag) | Hard limit for a whole run, up to 1200 |

## 🐞 Debugging

| Variable | Purpose |
| :--- | :--- |
| `IRISVEIL_DEBUG=1` | Print operator detail behind error messages |
| `NO_COLOR`, `FORCE_COLOR` | Turn terminal colour off, or force it into a pipe |

## 💸 Free model providers

IrisVeil talks to any OpenAI-compatible chat-completions API.

| Provider | Setup | Notes |
| :--- | :--- | :--- |
| **[Groq](https://console.groq.com/keys)** (default) | `LLM_PROVIDER=groq` | Fast. The free tier's 8K tokens per minute is the limit you'll hit: about 25 runs a day. |
| **[Google Gemini](https://aistudio.google.com/apikey)** | `LLM_PROVIDER=gemini` | Free quotas are per project and shown in AI Studio. |
| **[OpenRouter](https://openrouter.ai/keys)** | `LLM_PROVIDER=openrouter`, `LLM_MODEL=<a :free model>` | The free model list changes often. |
| **[Ollama](https://ollama.com)** | `LLM_PROVIDER=ollama`, `LLM_MODEL=<pulled model>` | Fully local and private; small models are less reliable at JSON. |
| **A local AI CLI** | `--claude`, `--codex`, `--antigravity`, `--grok` | No key; uses your plan. See [Local AI CLIs](Local-AI-CLIs). |
