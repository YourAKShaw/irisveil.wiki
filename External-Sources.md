# 📰 External Sources

By default IrisVeil reads only the company's **own website**, plus any recipient profile files you give it. Sometimes the useful fact isn't on the site: a launch covered in the press, a funding round, a new office. **External sources** let you add those pages yourself, without weakening IrisVeil's rule that every fact must be quoted and checked, and without ever passing a third party's words off as the company's.

> **Opt-in, user-supplied, bounded.** IrisVeil never searches, never picks URLs and never lets the model browse. It reads only the pages you name, through the same protected fetcher, within a fixed budget.

## Using it

**CLI:** repeat `--source` up to three times.

```sh
irisveil linear.app --source 'https://en.wikipedia.org/wiki/Linear_(software)'
irisveil acme.com --source https://news.example/acme-series-b --source https://press.example/acme-hub
```

Quote URLs that contain `(`, `)`, `&` or `?` so your shell doesn't interpret them.

**Web app:** the **External sources** field takes one URL per line (up to 3). Leave it empty for the default first-party run.

**API:** add a `sources` array to `POST /api/runs`.

```json
{ "url": "linear.app", "sources": ["https://en.wikipedia.org/wiki/Linear_(software)"] }
```

Sources are normalised like the company URL (`https://` added when missing, fragments removed) and deduplicated. More than three is a validation error. Results from the cache are keyed on the sources too, so adding one gives a fresh run.

## What happens to a source

```mermaid
flowchart LR
    U["Your URLs<br/>(max 3)"] --> F["SSRF-guarded fetch<br/>same limits as the site"]
    F --> S{"Usable?"}
    S -- "failed, not HTML,<br/>no readable text,<br/>duplicate, or<br/>company's own site" --> W["Skipped + warning"]
    S -- "yes" --> B["Snippet selection<br/>within EXTERNAL_SOURCE_CHARS"]
    B --> L["Labelled THIRD-PARTY SOURCE<br/>in the research prompt"]
    L --> V["Same provenance check<br/>+ claim audit"]
    V --> C["Cross-source conflict check"]
    C --> R["Brief: facts tagged third_party<br/>Drafts: must attribute them"]
```

### 1. Fetching under the same rules

Each source goes through `fetchHtml`: http(s) only, ports 80 and 443, connect-time IP checks on every redirect (no private, loopback, link-local, metadata or reserved addresses), per-page timeout, size cap and redirect limit. All sources are fetched in parallel after the company site.

A source is **skipped, with a warning, not a failed run** when it:

| Reason | Why |
| :--- | :--- |
| Fails to load, or answers HTTP 4xx/5xx | Enrichment is optional; the first-party run still stands |
| Isn't HTML | Same rule as the company site |
| Has almost no readable text (under 80 characters) | Nothing quotable |
| Duplicates another source | Syndicated copies of one article are one source, not corroboration |
| Redirects (or points) to the company's own site or a subdomain of it | That isn't an independent source; use it as the company URL instead |

The result's `warnings` list each skip as *"External source … was not used: <reason>."*

### 2. Staying inside the context budget

All sources in a run share **`EXTERNAL_SOURCE_CHARS`** (default **4,000**, range 500–12,000), split evenly between them. This is separate from the ~9,000-character budget for the company site, so adding sources never squeezes out first-party text.

When a page is longer than its share, IrisVeil doesn't just cut it off at the top. `selectSnippets` splits it into paragraphs and scores each one deterministically: paragraphs that mention the company's name terms (the site name and the first label of its domain) rank first, and earlier paragraphs win ties. It then keeps the best paragraphs that fit, **in their original order**. The same input always gives the same output. The result warns *"<host> was trimmed to its N most relevant characters."*

No embeddings, vector store or index are involved. For at most three pages per run, deterministic ranking is cheaper, reproducible and easy to test.

### 3. Labelling in the research prompt

Third-party pages appear as `=== THIRD-PARTY SOURCE (not the company's site): <url> ===`. Only when at least one is present, the prompt adds a rule: take 0 to 3 signals from each, write the claim **as reported by that source** (*"TechWire reports that …"*), never as the company's statement, use that page's URL, and use the page only if it's clearly about this company. A run without sources gets exactly the same prompt as before.

### 4. Verification is unchanged

Third-party facts pass the same [provenance check and claim audit](Claim-Verification) as company facts. A real quote paired with an overstated claim is dropped whichever page it came from.

### 5. Cross-source conflicts

If a third-party fact and a company-site fact about the same subject contradict each other, **both are withheld** with verdict `conflict` and a warning: *"N fact(s) were withheld because a third-party source and the company's site disagree."* IrisVeil can't know which side is right, so it uses neither. See [Claim Verification → Stage 4](Claim-Verification#stage-4-cross-source-conflicts).

## Provenance on every fact

Every source and every fact now records where it came from:

| Field | Values | Meaning |
| :--- | :--- | :--- |
| `sourceType` | `company_site`, `third_party`, `recipient_profile` | The kind of page the quote was **found on** |
| `retrievedAt` | ISO timestamp | When IrisVeil read that page |
| `sourceUrl` | URL | The page the quote was found on |

`result.sources` lists every page read with the same fields; `stats.externalSourcesRead` counts usable external pages, and `input.sources` echoes what you asked for.

### No source laundering

The model also cites a `sourceUrl`, but IrisVeil **doesn't trust it**. It searches for the quote on the cited page first, then on every other page, and the page where the quote is actually found decides the fact's `sourceUrl`, `sourceType` and `retrievedAt`. If the model cites the company homepage for a sentence that only appears in a news story, the fact becomes `third_party` with the story's URL. A third party's words can't become a company statement by mislabelling.

## How reports reach the drafts

In the drafting prompt, third-party facts are tagged `[reported by <site>]`. When any are present, a rule requires the email to attribute them (for example *"I read on Wikipedia that …"*) and never present them as something the company said. The web app shows *"reported by a third party at …"*, the terminal *"(third-party report)"*, and Markdown links the quote as *"third-party report"*.

## Measured so far

A live comparison on linear.app with Claude Code:

| | First-party only | + Wikipedia page |
| :--- | :---: | :---: |
| Pages read | 4 | 4 + 1 external |
| Facts proposed / kept | 7 / 2 | 8 / 5 |
| Third-party facts kept | 0 | 1 (Series C size and headcount, attributed to Wikipedia) |
| Prompt tokens | 4,462 | 5,561 |
| Duration | 40.8 s | 44.9 s |

The audit also dropped a second Wikipedia fact because its quote said only "it" rather than naming Linear. One draft wrote *"I read on Wikipedia that …"*. Kept-fact counts vary run to run because the audit is strict, so **two runs are not a benchmark**. Enrichment stays opt-in until labeled scenarios show it adds enough supported facts to justify the cost.

## Trust and limits

- **Third-party pages can be wrong, stale or about a similarly named company.** Attribution makes that visible; it doesn't make it true.
- **Conflict detection is rule-based.** A disagreement in meaning that the guards can't see isn't caught.
- **Unconfirmed reports can be kept.** A report the company's site neither confirms nor denies can be accepted, labelled as a third-party report.
- **Backends.** Source retrieval is independent of the model transport: the same checks run with an API provider or a local CLI. Live runs so far used `--claude`; API-provider runs are covered by tests with a fake OpenAI-compatible server.
- **More fetches mean more surface.** Every external page is untrusted text, labelled as such, and goes through the same SSRF and prompt-injection defences. See [Security and Privacy](Security-and-Privacy).

## Where it lives in the code

| File | What it holds |
| :--- | :--- |
| [`src/sources.ts`](https://github.com/YourAKShaw/irisveil/blob/main/src/sources.ts) | `fetchExternalSources`, `selectSnippets`, `isSameSite`, `MAX_EXTERNAL_SOURCES` |
| [`src/site.ts`](https://github.com/YourAKShaw/irisveil/blob/main/src/site.ts) | `SourceType`, `SourcePage`, the guarded fetcher |
| [`src/research.ts`](https://github.com/YourAKShaw/irisveil/blob/main/src/research.ts) | Third-party labels, attribution by found page, `withholdConflicts` |
| [`src/pipeline.ts`](https://github.com/YourAKShaw/irisveil/blob/main/src/pipeline.ts) | Input validation, fetch order, warnings, result fields |
