# 🔐 Security and Privacy

IrisVeil fetches URLs that strangers type and feeds the pages to a model, so it assumes **every page and every model response may be hostile**.

| Threat | Defence |
| :--- | :--- |
| **SSRF** | http(s) on ports 80 and 443 only, no credentials in URLs, and the resolved IP is checked at connect time on every redirect, which also blocks DNS rebinding. Private, loopback, link-local (including cloud metadata), CGNAT and reserved ranges are refused. |
| **Prompt injection** | Page text is labelled untrusted, the model has no tools, outputs are schema-validated, facts must be verbatim quotes, and drafts with links are repaired or discarded. The tests include a page that tells the model to put a phishing link in every email. |
| **Untrusted uploads** | Profile files are capped at 2 MB, type-checked, and PDFs are parsed with script evaluation off. |
| **Local AI CLIs** | One headless turn per call in an empty temporary folder, with tools and web search off where possible and a read-only sandbox for Codex. |
| **Output safety** | The browser renders with `textContent` under a strict Content Security Policy, and the terminal strips control and bidi characters. |
| **Abuse and cost** | Same-origin JSON-only POSTs, a 6 MB body cap, per-IP limits, a concurrency cap, a daily budget, a cache, and runs abort when the visitor disconnects. |

## Your data

- **No database.** Results live in memory for the cache window only.
- **What reaches your model provider:** page text, any recipient profile text, your offer and the recipient's name. With a local AI CLI, that's the CLI's provider.
- **Logs** record hostname, outcome, timing and token counts, never page or profile text.
- **IrisVeil never sends email.** It produces drafts for a person to review and send.

## Reporting a vulnerability

Please **don't open a public issue**. Report it privately through [GitHub's private vulnerability reporting](https://github.com/YourAKShaw/irisveil/security/advisories/new). The full policy is in [SECURITY.md](https://github.com/YourAKShaw/irisveil/blob/main/SECURITY.md).
