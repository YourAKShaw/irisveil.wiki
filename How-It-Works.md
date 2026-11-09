# 🧩 How It Works

IrisVeil separates **finding facts** from **writing emails**, and puts a deterministic check in between. The drafting step never sees anything that wasn't verified.

```mermaid
flowchart LR
    A["Company URL"] --> B["Fetch homepage<br/>+ up to 3 key pages"]
    P["LinkedIn PDF<br/>X Markdown"] --> C
    B --> C["Extract readable text"]
    C --> D["Model: propose facts<br/>with verbatim quotes"]
    D --> E{"Quote found in<br/>the source text?"}
    E -- "no" --> X["Drop the claim"]
    E -- "yes" --> F["Verified facts"]
    F --> G["Model: draft 3 emails<br/>from verified facts only"]
    G --> H{"Rules pass?<br/>no links, no placeholders,<br/>cites real facts"}
    H -- "no, once" --> G
    H -- "yes" --> I["Brief + drafts"]
```

## The five stages

| Stage | What happens |
| :--- | :--- |
| **1. Fetch** | Loads the URL, then up to three same-site pages most likely to hold useful facts (about, pricing, customers, product, careers), skipping login, legal and file links. Every request passes SSRF checks, a deadline and a size cap. Profile files are read in parallel. |
| **2. Extract** | Strips scripts, styles, navigation, footers and forms; keeps headings and lists. Site text is trimmed to about 9,000 characters so a run fits free-tier limits. LinkedIn PDFs are converted to text with script evaluation off. |
| **3. Research** | The model returns a company profile, facts (category, one-line claim, exact quote, source) and hypotheses that cite fact ids. Output is schema-validated, with one repair attempt. |
| **4. Verify** | Each quote is normalised (case, curly quotes, dashes, whitespace) and must appear in the source text, with every fragment in order if the model used an ellipsis. Unverified facts are dropped, and so are hypotheses that relied only on them. |
| **5. Draft** | Only verified facts reach this prompt. Each draft must cite a real fact, include a company fact, use the recipient's profile when one was given, stay within length limits, and contain no URLs or placeholders. Failing drafts get one repair attempt. |

## Why it's built this way

- **Quote verification in code, not model self-checking.** A second model pass can also hallucinate; a substring check can't. It costs nothing and makes failures visible: "1 dropped".
- **Website-grounded, not web search.** Every fact can be checked against text IrisVeil fetched itself, for free.
- **Two model calls per run.** Separating research from drafting is what lets drafting see only verified facts, and it keeps a run inside free-tier per-minute limits.
- **One OpenAI-compatible client, no SDK.** One code path covers Groq, Gemini, OpenRouter, Ollama and OpenAI, plus a separate client for local AI CLIs.
- **No web framework, no database.** Five routes and in-memory limits fit a single free instance.

## Limits worth knowing

- **Verification proves the quote exists, not that the claim is faithful.** Read the quote, and read every draft before sending.
- **JavaScript-only sites** return "not enough readable text"; IrisVeil doesn't run a browser.
- **Some sites block bots.** IrisVeil identifies itself honestly as `IrisVeilBot`.
- **Prompts are tuned for English.**
