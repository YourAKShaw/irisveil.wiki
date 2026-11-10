# 🧩 How It Works

IrisVeil separates **finding facts** from **writing emails**, and puts two checks in between: a deterministic quote check, then an audit of whether each quote supports its claim. The drafting step never sees anything that wasn't verified.

```mermaid
flowchart LR
    A["Company URL"] --> B["Fetch homepage<br/>+ up to 3 key pages"]
    S["Optional --source URLs<br/>(third-party, max 3)"] --> C
    P["LinkedIn PDF<br/>X Markdown"] --> C
    B --> C["Extract readable text"]
    C --> D["Model: propose facts<br/>with verbatim quotes"]
    D --> E{"Quote found in<br/>the source text?"}
    E -- "no" --> X["Drop the claim"]
    E -- "yes" --> R{"Claim supported<br/>by its quote?<br/>rules, then model audit"}
    R -- "contradicted / not supported<br/>/ sources conflict" --> X
    R -- "supported" --> F["Verified facts"]
    F --> G["Model: draft 3 emails<br/>from verified facts only"]
    G --> H{"Rules pass?<br/>no links, no placeholders,<br/>cites real facts"}
    H -- "no, once" --> G
    H -- "yes" --> I["Brief + drafts"]
```

## The six stages

| Stage | What happens |
| :--- | :--- |
| **1. Fetch** | Loads the URL, then up to three same-site pages most likely to hold useful facts (about, pricing, customers, product, careers), skipping login, legal and file links. Every request passes SSRF checks, a deadline and a size cap. Profile files are read in parallel. Only if you added `--source` URLs are those third-party pages fetched too, under the same rules; see [External Sources](External-Sources). |
| **2. Extract** | Strips scripts, styles, navigation, footers and forms; keeps headings and lists. Site text is trimmed to about 9,000 characters so a run fits free-tier limits; external sources share a separate `EXTERNAL_SOURCE_CHARS` budget with deterministic snippet selection. LinkedIn PDFs are converted to text with script evaluation off. |
| **3. Research** | The model returns a company profile, facts (category, one-line claim, exact quote, source) and hypotheses that cite fact ids. Output is schema-validated, with one repair attempt. |
| **4. Verify** | Each quote is normalised (case, curly quotes, dashes, whitespace) and must appear in the source text, with every fragment in order if the model used an ellipsis. Unverified facts are dropped, and so are hypotheses that relied only on them. Each fact takes its `sourceUrl`, `sourceType` and `retrievedAt` from the page the quote was really found on. |
| **5. Audit** | Deterministic guards reject clear contradictions (flipped negation, scope beyond "only", numeric bounds). One batched model call then judges every remaining claim against its own quote; only `supported` claims are kept, and anything uncertain is dropped. With external sources, contradictions between a third-party report and the company's site withhold both facts. Every drop records its verdict, validator and reason. See [Claim Verification](Claim-Verification). |
| **6. Draft** | Only the company name and verified facts reach this prompt, never the model's unaudited company summary. Third-party facts are tagged as reports and must be attributed. Each draft must cite a real fact, include a company fact, use the recipient's profile when one was given, stay within length limits, and contain no URLs or placeholders. Failing drafts get one repair attempt. |

## Why it's built this way

- **Provenance in code, support by a fail-closed audit.** A substring check can't hallucinate, so quote existence stays in code. Whether a quote *supports* a claim needs language understanding, so a constrained model audit runs after cheap rules, and its mistakes cost a fact rather than credibility.
- **Website-grounded, not web search.** Every fact can be checked against text IrisVeil fetched itself, for free. Outside pages come only from URLs you choose, and they're labelled as third-party.
- **Three model calls per run.** Research, claim audit and drafting. Separating them is what lets drafting see only verified facts and keeps the judge independent of the model that wrote the claims; the audit is batched and small to stay inside free-tier per-minute limits.
- **One OpenAI-compatible client, no SDK.** One code path covers Groq, Gemini, OpenRouter, Ollama and OpenAI, plus a separate client for local AI CLIs.
- **No web framework, no database.** Five routes and in-memory limits fit a single free instance.

## Limits worth knowing

- **The claim audit is a model judgement, not proof.** It fails closed, so its usual error is dropping a good fact. Read the quote, and read every draft before sending.
- **JavaScript-only sites** return "not enough readable text"; IrisVeil doesn't run a browser.
- **Some sites block bots.** IrisVeil identifies itself honestly as `IrisVeilBot`.
- **Prompts are tuned for English.**
