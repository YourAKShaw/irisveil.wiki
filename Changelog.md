# 🗒️ Changelog

Merged pull requests, newest first, grouped by [Conventional Commit](https://www.conventionalcommits.org/) type. For everything else, see the [commit history](https://github.com/YourAKShaw/irisveil/commits/main) and the [issue list](https://github.com/YourAKShaw/irisveil/issues?q=is%3Aissue).

## ✨ Features

### Opt-in external sources with provenance · [#12](https://github.com/YourAKShaw/irisveil/pull/12) · 2026-11-10

Resolves [#10](https://github.com/YourAKShaw/irisveil/issues/10).

- **New:** `--source <url>` (up to 3), an **External sources** web field, and `sources` in the API. Off by default.
- External pages use the same SSRF-guarded fetcher. Duplicates, failures and pages that redirect back to the company's site are skipped with warnings.
- A shared `EXTERNAL_SOURCE_CHARS` budget (default 4,000) with deterministic, company-relevant snippet selection and trimming warnings.
- Every page and fact records `sourceType` and `retrievedAt`, taken from the page the quote was really found on, which prevents source laundering.
- Third-party facts are written and shown as reports, and drafts must attribute them.
- Contradictions between a third-party report and the company's site withhold both facts (`conflict`).
- **New result fields:** `input.sources`, `sources[].sourceType`, `sources[].retrievedAt`, `signals[].sourceType`, `signals[].retrievedAt`, `stats.externalSourcesRead`. All additive.

Details: [External Sources](External-Sources).

## 🐛 Fixes

### Audit claims against their evidence · [#11](https://github.com/YourAKShaw/irisveil/pull/11) · 2026-11-10

Resolves [#9](https://github.com/YourAKShaw/irisveil/issues/9).

- **Problem:** a real quote could be paired with a claim that reversed or overstated it, and the claim was accepted, because only the quote's existence was checked.
- **New:** deterministic contradiction guards (negation parity, scope beyond "only", numeric bounds) and a fail-closed semantic claim audit (one batched model call). Only `supported` claims are kept.
- Dropped claims record `sourceUrl`, `verdict`, `validator` and `reason`; kept facts record `validatedBy`.
- The drafting prompt no longer receives the model's unaudited company summary.
- A 36-case labeled evaluation set and `eval/claims.ts` measure false acceptance and false rejection.
- **Behaviour change:** a run makes three model calls instead of two, and stops with `INSUFFICIENT_EVIDENCE` when the audit supports nothing.

Details: [Claim Verification](Claim-Verification).
