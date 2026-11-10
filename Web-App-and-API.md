# 🌐 Web App and API

```sh
irisveil serve            # or: npm start, npm run dev:serve
irisveil serve --claude   # answered by a local AI CLI
```

Open `http://127.0.0.1:3000`. The page uses no framework, makes no third-party requests and self-hosts its fonts.

## The form

| Field | Notes |
| :--- | :--- |
| **Your name**, **Your company** | Signed at the end of every draft; default to `.env` |
| **What you're offering** | What you sell; up to 500 characters |
| **Company website** | The only required field |
| **Who it's for** | `Name, Role`, for example `Cristina Cordova, Chief Operating Officer` |
| **Their LinkedIn PDF** | Optional upload; see [Personalize with LinkedIn and X](Personalize-with-LinkedIn-and-X) |
| **Their X profile (.md)** | Optional upload; **see the prompt** opens the Grok prompt with a copy button |
| **External sources** | Optional, up to 3 URLs, one per line; see [External Sources](External-Sources) |

Results show each verified fact with its highlighted source quote (third-party facts are marked *reported by a third party*), a collapsible list of dropped claims with their reasons, and the three drafts in tabs with **Copy email** and **Download brief** buttons.

## Endpoints

| Endpoint | Purpose |
| :--- | :--- |
| `GET /` | The web app |
| `GET /healthz` | Health check: `{"status":"ok","version":"1.0.0"}` |
| `GET /api/meta` | Model, provider, sender profile, source code URL and today's remaining demo runs |
| `POST /api/runs` | Start a run; streams progress and the result |

## Starting a run

```json
{
  "url": "linear.app",
  "recipient": "Cristina Cordova, Chief Operating Officer",
  "offer": "AI agents for founder-led teams",
  "senderName": "Ayush",
  "senderCompany": "YourAKShaw",
  "linkedin": { "name": "Profile.pdf", "data": "<base64>" },
  "x": { "name": "cjc.md", "data": "<base64>" },
  "sources": ["https://en.wikipedia.org/wiki/Linear_(software)"]
}
```

Only `url` is required. Sender fields default to `.env`; profile files are optional, up to 2 MB each; `sources` is optional, at most 3. The cache key includes the sources.

```sh
curl -N -X POST http://127.0.0.1:3000/api/runs \
  -H 'content-type: application/json' \
  -d '{"url":"posthog.com","recipient":"Cristina Cordova, Chief Operating Officer"}'
```

The response is [newline-delimited JSON](https://github.com/ndjson/ndjson-spec): progress events, then one `result` or `error` event.

```json
{"type":"progress","stage":"fetch","message":"Reading posthog.com"}
{"type":"progress","stage":"verify","message":"Verified 5 of 7 claims against the source text (dropped 2)"}
{"type":"result","cached":false,"result":{"company":{},"signals":[],"emails":[],"stats":{}},"markdown":"# ..."}
```

Requests that fail validation or limits before a run starts get a normal JSON error with an HTTP status: 400, 403, 429 with `Retry-After`, or 503. Each fact in `signals` carries `sourceType` and `retrievedAt`; each entry in `dropped` carries `reason` and, when a consistency check ran, `sourceUrl`, `verdict` and `validator` (see [Claim Verification](Claim-Verification#the-audit-trail)). The full result shape is the `IrisVeilResult` type in [`src/pipeline.ts`](https://github.com/YourAKShaw/irisveil/blob/main/src/pipeline.ts).

## Source code notice

The footer links to the license and to the source code of the running version, set by `IRISVEIL_SOURCE_URL`. If you run a **modified** IrisVeil as a network service, the AGPL-3.0 requires you to point it at your own source. See [Contributing and License](Contributing-and-License).
