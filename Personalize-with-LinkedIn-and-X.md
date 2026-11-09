# 👤 Personalize with LinkedIn and X

Company facts make an email relevant. Facts about the person make it personal. LinkedIn and X block automated reads, so IrisVeil takes the recipient's profiles as files you download yourself. Use either one, or both.

## 🔗 LinkedIn: the PDF resume

Every LinkedIn profile can be saved as a PDF.

1. Open the person's profile on LinkedIn.
2. Click **More**, then **Save to PDF**.
3. Pass the file to IrisVeil:

```sh
irisveil linear.app --to "Cristina Cordova" --linkedin ~/Downloads/Profile.pdf
```

In the web app, upload it in **Their LinkedIn PDF**.

## 𝕏 X: a Markdown export from Grok

Grok can read X, so ask it for a Markdown export. Paste this prompt into [Grok](https://grok.com), replace `USERNAME` with their handle (without the @), and save the answer as a `.md` file:

```text
Create a Markdown profile export of the X account @USERNAME for B2B sales research.
Include only professional, publicly posted information. Use these sections:

# @USERNAME
## Bio
Their current bio, copied exactly.
## Role and company
Current role, company and past companies, as stated on X.
## Topics they post about
3 to 6 work topics, one line each.
## Recent posts
10 recent original posts about work, product, industry or hiring. Copy each
post's text exactly, word for word, with its date. Skip replies and reposts.

Do not paraphrase quoted text, do not guess, and leave out personal life,
family, health, politics, religion and location. Output only the Markdown.
```

Then:

```sh
irisveil linear.app --to "Cristina Cordova" --x ~/Downloads/cjc.md
```

In the web app, upload it in **Their X profile (.md)**. The **see the prompt** link under that field opens this prompt with a copy button.

> **Why "copy exactly"?** IrisVeil keeps a fact only if its quote appears word for word in the file. Paraphrased posts produce quotes that can't be verified, and those facts are dropped.

## 🧠 What IrisVeil does with them

- Reads each file next to the company's website: up to **2 MB** per file.
- Keeps **1 to 3 professional facts from each profile**, such as role, past companies, what they lead, or posts on work topics, each with a verbatim quote.
- **Never uses** personal life, family, health, politics, religion or location.
- Builds **every draft on company facts**, and when profile facts exist, weaves at least one into **every draft**, using each profile across the three.
- Checks the drafts and asks the model to rewrite any that skip the personal detail. A draft that still skips it is kept and flagged in the warnings.

## Both together

```sh
irisveil linear.app --to "Cristina Cordova, Chief Operating Officer" \
  --linkedin ~/Downloads/Profile.pdf --x ~/Downloads/cjc.md
```

> **Tip:** with both files, the prompt is large. On Groq's free tier you can hit the per-minute token limit; a [local AI CLI](Local-AI-CLIs) such as `--claude` handles it comfortably.

## When something's wrong

| Message | Meaning |
| :--- | :--- |
| `The LinkedIn file must be the PDF from More → Save to PDF` | The file given as the LinkedIn PDF isn't a PDF. |
| `The X file must be the Markdown (.md) export from Grok` | The file given as the X export is a PDF or binary. |
| `No usable professional details were found in the …` | The file was read but nothing in it could be verified; the drafts use company facts only. |
