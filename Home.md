<div align="center">

<img src="https://raw.githubusercontent.com/YourAKShaw/irisveil/main/public/favicon.svg" width="96" height="96" alt="IrisVeil logo">

# IrisVeil Wiki

**Cold emails built on facts you can check.**

IrisVeil reads a company's website, keeps only the claims it can quote word for word, and drafts three first-touch emails from them.

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-5B3FD6?style=flat-square)](https://github.com/YourAKShaw/irisveil/blob/main/LICENSE)
[![Node.js 22+](https://img.shields.io/badge/Node.js-22%2B-334155?style=flat-square)](https://github.com/YourAKShaw/irisveil/blob/main/.nvmrc)
[![Open source](https://img.shields.io/badge/Open%20source-yes-5B3FD6?style=flat-square)](https://github.com/YourAKShaw/irisveil)

[Repository](https://github.com/YourAKShaw/irisveil) · [Getting started](Getting-Started) · [CLI reference](CLI-Reference) · [Report an issue](https://github.com/YourAKShaw/irisveil/issues/new/choose)

</div>

---

## ✨ Why IrisVeil

AI research tools tend to invent details: a funding round that never happened, a customer the company doesn't have. One invented fact makes an email worse than a generic one.

IrisVeil has one hard rule: **an email may only use facts found, word for word, in the sources you gave it, and supported by that quote.** The model proposes each fact together with an exact quote. IrisVeil checks the quote against the text it actually read, audits whether the quote really says what the claim says, and throws away anything that fails either check. You see what was kept, what was dropped, and which facts each draft is built on.

![IrisVeil results: verified facts with highlighted source quotes beside an email draft](https://raw.githubusercontent.com/YourAKShaw/irisveil/main/docs/screenshot.png)

## 🧭 Find your way

| | Page | Read it when you want to |
| :---: | :--- | :--- |
| 🚀 | **[Getting Started](Getting-Started)** | Install IrisVeil and run your first research in five minutes |
| 💻 | **[CLI Reference](CLI-Reference)** | Look up every command, flag, exit code and output format |
| 🤖 | **[Local AI CLIs](Local-AI-CLIs)** | Run without an API key, through Claude Code, Codex, Antigravity or Grok |
| 👤 | **[Personalize with LinkedIn and X](Personalize-with-LinkedIn-and-X)** | Add the recipient's LinkedIn PDF and an X export made with Grok |
| 🌐 | **[Web App and API](Web-App-and-API)** | Use the browser app or call the streaming JSON API |
| ⚙️ | **[Configuration](Configuration)** | Set providers, sender details, limits and timeouts |
| 🧩 | **[How It Works](How-It-Works)** | Understand fetching, research, verification and drafting |
| 🛡️ | **[Claim Verification](Claim-Verification)** | See how quotes are checked, how claims are audited, and what every verdict means |
| 📰 | **[External Sources](External-Sources)** | Add news or press pages with `--source`, safely attributed as third-party reports |
| 📖 | **[Glossary](Glossary)** | Look up a term: verdicts, validators, source types, fail closed |
| 🗒️ | **[Changelog](Changelog)** | See what changed in recent releases |
| ☁️ | **[Deployment](Deployment)** | Put the web app online for free on Render |
| 🔐 | **[Security and Privacy](Security-and-Privacy)** | See how IrisVeil handles hostile pages, untrusted models and your data |
| 🩺 | **[Troubleshooting](Troubleshooting)** | Fix the errors you're most likely to see |
| 🤝 | **[Contributing and License](Contributing-and-License)** | Contribute, sign the CLA, and understand the AGPL-3.0 |

## ⚡ The 30-second version

```sh
git clone https://github.com/YourAKShaw/irisveil.git && cd irisveil
npm install && cp .env.example .env     # add a free Groq key, or use --claude below
npm run dev -- linear.app --to "Cristina Cordova, Chief Operating Officer" --claude
```

You get a cited research brief and three drafts, each showing the facts it relies on. IrisVeil never sends email: you review and send.

## 📦 What you get

| | |
| :--- | :--- |
| **A cited research brief** | What the company sells, who it serves, and 3 to 7 outreach-worthy facts, each with its exact quote and source page. |
| **An audit trail** | "5 of 7 claims verified, 2 dropped": what the model tried to claim, what IrisVeil refused to use, and why: quote missing, contradicted, not supported, or sources in conflict. |
| **Opt-in outside sources** | Up to three news or press pages you choose, labelled as third-party reports and never passed off as the company's words. |
| **Three distinct drafts** | Three angles, 60 to 130 words each, ready to copy. No links, no `[Name]` placeholders, no invented metrics. |
| **Personal context, when you have it** | Facts from the recipient's LinkedIn PDF and X profile, verified the same way and woven into every draft. |
| **$0 to run** | Free model tiers, a local AI CLI you already pay for, or a free Render deployment. |
