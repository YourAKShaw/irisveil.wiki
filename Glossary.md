# 📖 Glossary

The terms IrisVeil uses in its results, logs and documentation, with what each one means precisely.

## Facts and claims

| Term | Definition |
| :--- | :--- |
| **Signal** / **fact** | One piece of research the model proposed: a `category`, a one-line `claim`, an exact `quote` and a `sourceUrl`. A *verified* fact has passed every check in [Claim Verification](Claim-Verification); only verified facts reach drafts. Results call them `signals`; the UI calls them facts. |
| **Claim** | The model's one-line statement of a fact, in its own words. It is what an email may repeat, so it's what the audit checks. |
| **Quote** | A verbatim excerpt (6–30 words) the model copied from a source page as evidence for the claim. |
| **Hypothesis** | An educated guess the model inferred from facts, with a `confidence` of `low`, `medium` or `high` and the ids it's `basedOn`. It's never stated as fact in drafts. A hypothesis is dropped when every fact it relied on was dropped. |
| **Company profile** | The model's summary of the company (`name`, `oneLiner`, `offering`, `audience`). It's shown in the brief but **not** quote-checked, so it never reaches the drafting prompt. |
| **Dropped claim** | A proposed fact that failed a check, kept in `result.dropped` with its reason for review. |
| **Category** | `product`, `customers`, `traction`, `hiring`, `pricing`, `positioning`, `team`, `person` or `other`. `person` is reserved for facts quoted from a recipient profile; IrisVeil corrects the category to match where the quote was found. |

## Verification

| Term | Definition |
| :--- | :--- |
| **Provenance** | Proof that the quote exists in text IrisVeil fetched. Checked in code after normalising case, quotes, dashes, ellipses and whitespace. Necessary, not sufficient. |
| **Support** / **entailment** | The quote, read alone, establishes the claim. Paraphrase is allowed; added facts, broader scope, stronger numbers or a different subject are not. |
| **Fail closed** | When IrisVeil can't establish support, for whatever reason (uncertainty, a missing verdict, no facts left), it rejects rather than accepts. Model errors in the audit stop the run instead of passing claims. |
| **Deterministic guards** | Code rules that catch clear contradictions: negation parity, scope beyond "only", and numeric bounds. They return `contradicted` or `unresolved`, never `supported`. |
| **Unresolved** | The guards found no contradiction. That is *not* evidence of support; the claim goes on to the semantic audit. |
| **Semantic audit** / **claim auditor** / **judge** | A constrained model call that judges each remaining claim against its own quote, in batches of up to 12. |
| **Negation parity** | Whether the claim and quote have an odd or even number of negations. A parity mismatch on the same subject means one reverses the other; matching parity keeps double negatives correct. |
| **Litotes** | Affirming by negating the opposite (*"not uncommon"* means *common*). The guards strip these before counting negations. |
| **Cross-source conflict** | A third-party fact and a company-site fact on the same subject that the guards find contradictory. Both are withheld. |
| **Hard negative** / **hard positive** | Evaluation cases that are deliberately tricky: high word overlap but different meaning, or different wording but the same meaning. |
| **False acceptance** | An unsupported or contradicted claim that IrisVeil kept. The error that matters most for trust. |
| **False rejection** | A supported claim that IrisVeil dropped. Costs a usable fact, not credibility. |

## Verdicts

| Verdict | Set by | Meaning | Kept? |
| :--- | :--- | :--- | :---: |
| `supported` | Judge | The quote establishes the claim | ✅ |
| `contradicted` | Guards or judge | The quote says the opposite, excludes the claim, or sets a limit the claim breaks | ❌ |
| `insufficient_evidence` | Judge | Related, but the quote doesn't establish the claim. Also used for `uncertain` answers and missing verdicts | ❌ |
| `uncertain` | Judge (internally) | The auditor couldn't tell; recorded as `insufficient_evidence` with reason `uncertain: …` | ❌ |
| `conflict` | Cross-source check | The fact contradicts a fact from the other kind of source | ❌ |

Provenance failures have no verdict; their reason is `quote not found on the fetched pages` or `duplicate quote`.

## Validators

Each check records a versioned id, so you can tell which layer decided and compare results across rule or prompt changes.

| Validator | Layer |
| :--- | :--- |
| `deterministic-guards@1` | The rule-based contradiction guards |
| `semantic-judge@1` | The model claim audit |
| `source-conflict@1` | The cross-source conflict check |

Kept facts list the layers they passed in `validatedBy`.

## Sources

| Term | Definition |
| :--- | :--- |
| **First-party** / `company_site` | Pages on the company's own site: the URL you gave and up to three same-site pages IrisVeil picked. |
| **Third-party** / `third_party` | A page you explicitly added with `--source`, written by someone other than the company. Facts from it are reports, not company statements. See [External Sources](External-Sources). |
| `recipient_profile` | A LinkedIn PDF or X Markdown export you supplied for the recipient. See [Personalize with LinkedIn and X](Personalize-with-LinkedIn-and-X). |
| `retrievedAt` | When IrisVeil read the page (ISO 8601). |
| **Source laundering** | Passing a third party's words off as the company's, for example by citing the company's URL for a quote from a news story. IrisVeil prevents it by attributing each fact to the page its quote was actually found on. |
| **Syndicated duplicate** | The same article republished at another URL. IrisVeil keeps the first copy and skips the rest. |
| **Snippet selection** | Deterministic choice of the most company-relevant paragraphs of a long external page, kept in original order, within the character budget. |
| **Context budget** | The hard limits on text sent to the model: about 9,000 characters for the company site, `EXTERNAL_SOURCE_CHARS` (default 4,000) shared by external sources, and 2 MB per profile file before extraction. |
| **SSRF** | Server-side request forgery: tricking a server into fetching internal addresses. Every fetch, external sources included, checks the resolved IP at connect time on each redirect. |

## Runs

| Term | Definition |
| :--- | :--- |
| **Run** | One end-to-end job: fetch, research, verify, audit, draft. |
| **Transport** | How IrisVeil reaches a model: an OpenAI-compatible API (Groq, Gemini, OpenRouter, Ollama, OpenAI) or a signed-in local CLI (`--claude`, `--codex`, `--antigravity`, `--grok`). The transport doesn't change which sources are read or how facts are checked. |
| **Model calls** | Three per run: research, claim audit, drafting. Each can take at most one repair attempt. |
| **Repair attempt** | One retry that feeds the model its schema or rule violations. |
| **Brief** | The research half of a result: company profile, verified facts, hypotheses and dropped claims. |
