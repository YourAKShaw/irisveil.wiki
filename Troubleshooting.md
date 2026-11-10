# 🩺 Troubleshooting

Start by re-running the failing command with `IRISVEIL_DEBUG=1` to see the detail behind the message.

## Setup and providers

| You see | Cause and fix |
| :--- | :--- |
| `LLM_API_KEY is required` | No key found. Create `.env` from `.env.example` where you run IrisVeil, export the variable, or use a [local AI CLI](Local-AI-CLIs) flag. |
| `The AI provider rejected the API key` | Wrong or revoked key, or a key for a different provider than `LLM_PROVIDER`. |
| `free-tier rate limit was reached` | Per-minute or per-day token limit. Wait for the time shown, lower `FETCH_MAX_PAGES`, use a smaller model, or switch to `--claude`. |
| `did not answer within 45 seconds` | The provider or model is slow or unavailable. Raise `LLM_TIMEOUT_SECONDS`, or try another model. |
| `could not find that model` | `LLM_MODEL` isn't available to your key. Check the provider's model list. |
| `used up its output budget` | A reasoning model spent its tokens thinking. Set `LLM_REASONING_EFFORT=low`. |

## Local AI CLIs

| You see | Cause and fix |
| :--- | :--- |
| `The claude command was not found` | The CLI isn't installed or isn't on your `PATH`. |
| `Claude Code exited with an error` | Usually not signed in. Run the CLI once on its own, sign in, and retry. |
| `Choose one of --claude, --codex, not several` | Use one CLI flag per command. |

## Websites

| You see | Cause and fix |
| :--- | :--- |
| `not enough readable text` | The site renders with JavaScript. Try a specific page such as `/about`, or another company. |
| `answered with HTTP 403` / `refused the connection` | The site blocks automated requests. Try another page or site. |
| `IrisVeil could not verify any facts` | The model paraphrased instead of quoting. Run again; if it repeats, try a larger model. |
| `found quotes on that website but could not confirm they support any claim` | The [claim audit](Claim-Verification) rejected every claim. Run again or try a larger model; `dropped` shows each verdict and reason. |
| Few facts kept, many `insufficient_evidence` drops | The audit is strict by design and fails closed. Check the reasons; if a supported claim keeps being dropped, report it with the claim and quote. |
| `External source … was not used: …` | The page failed, wasn't HTML, had no readable text, duplicated another source, or redirected to the company's own site. The run continues without it. |
| `… was trimmed to its N most relevant characters` | The page exceeded its share of `EXTERNAL_SOURCE_CHARS`; raise it (up to 12,000) if you need more. |
| `fact(s) were withheld because a third-party source and the company's site disagree` | A [cross-source conflict](Claim-Verification#stage-4-cross-source-conflicts); both facts are in `dropped` with verdict `conflict`. |
| `Add at most 3 external sources` | Pass `--source` at most three times. |
| `Unknown option '--source https://…'` | Your shell passed the flag and URL as one argument. Put them as separate words and quote the URL. |

## Profiles

| You see | Cause and fix |
| :--- | :--- |
| `The LinkedIn file must be the PDF…` | Use the PDF from **More → Save to PDF** on the profile. |
| `The X file must be the Markdown (.md) export…` | Save Grok's answer as a `.md` text file. |
| `No usable professional details were found…` | Nothing in the file could be quoted exactly. For X, make sure Grok copied posts word for word. |

## Web app

| You see | Cause and fix |
| :--- | :--- |
| Deployed page takes a minute to load | The free Render instance was asleep; it wakes on the first request. |
| `You've hit the demo limit` | Per-IP rate limit; wait, or run IrisVeil locally. |
| `Today's free demo quota is used up` | The daily budget resets at 00:00 UTC. |

Still stuck? Open an issue with the [issue forms](https://github.com/YourAKShaw/irisveil/issues/new/choose). Never paste API keys, `.env` contents or private URLs.
