# 🚀 Getting Started

From a fresh clone to your first verified brief in about five minutes.

## 1. Check what you need

| Requirement | Why |
| :--- | :--- |
| **Node.js 22.12 or later** | IrisVeil runs on Node; check with `node --version`. |
| **One way to reach a model** | Either a free API key from [Groq](https://console.groq.com/keys) (the default), or an AI coding CLI you're already signed in to: Claude Code, Codex, Antigravity or Grok. See [Local AI CLIs](Local-AI-CLIs). |

## 2. Install

```sh
git clone https://github.com/YourAKShaw/irisveil.git
cd irisveil
npm install
cp .env.example .env
```

## 3. Configure `.env`

Open `.env` and set:

```ini
# Pick one: an API key...
LLM_PROVIDER=groq
LLM_API_KEY=gsk_your_key_here

# ...and describe yourself, so the drafts sound like you
SENDER_NAME=Ayush
SENDER_COMPANY=YourAKShaw
SENDER_OFFER=We design and ship AI agents and workflow automation for founder-led teams.
```

Using a local AI CLI instead? Leave `LLM_API_KEY` empty and add a flag such as `--claude` to your commands. Every other setting is optional; see [Configuration](Configuration).

## 4. Run your first research

```sh
npm run dev -- linear.app --to "Cristina Cordova, Chief Operating Officer"
```

IrisVeil prints a masthead, live progress, then the brief: the company profile, each verified fact with its quote and source, and three drafts ready to copy.

## 5. Make it personal (optional)

Add the recipient's LinkedIn PDF, their X profile export, or both:

```sh
npm run dev -- linear.app --to "Cristina Cordova, Chief Operating Officer" \
  --linkedin ~/Downloads/Profile.pdf --x ~/Downloads/cjc.md --claude
```

How to get those files: [Personalize with LinkedIn and X](Personalize-with-LinkedIn-and-X).

## 6. Try the web app

```sh
npm run dev:serve              # http://127.0.0.1:3000, using the key in .env
npm run dev -- serve --claude  # the same, answered by Claude Code
```

## 7. Install the `irisveil` command (optional)

```sh
npm run build && npm link
irisveil posthog.com --out posthog-brief.md
```

Run it from a directory that has your `.env`, or export the variables in your shell.

---

**Next:** [CLI Reference](CLI-Reference) · [How It Works](How-It-Works)
