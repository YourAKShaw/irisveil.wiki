# ☁️ Deployment

The repository includes a [Render Blueprint](https://github.com/YourAKShaw/irisveil/blob/main/render.yaml) for a free, always-available demo. [Render's free web services](https://render.com/docs/free) get 750 instance hours a month.

## Deploy on Render

1. Fork or push the repository to your GitHub account.
2. In Render, choose **New → Blueprint**, connect the repository, and confirm the `irisveil` service.
3. Paste your Groq key when Render asks for `LLM_API_KEY`. It's stored in Render, never in git.
4. Wait for the build (`npm ci --include=dev && npm run build`), open the `onrender.com` URL, and check `/healthz`.

## What the Blueprint sets

| Setting | Why |
| :--- | :--- |
| `HOST=0.0.0.0` | Accept traffic from Render's router |
| `TRUST_PROXY_HOPS=1` | Read real client IPs for rate limits |
| One run in flight | Stay under Groq's per-minute token limit |
| `DAILY_RUN_LIMIT=25` | Stay inside Groq's free daily token quota |

## Free plan behaviour

- The service **sleeps after 15 minutes without traffic** and takes about a minute to wake. Open it before you share or record a demo.
- Render says free instances aren't meant for production.
- When the daily budget is used up, visitors see a clear message with a link to run IrisVeil themselves.

To tune `DAILY_RUN_LIMIT`, look at the `tokens` field on `run` log lines in Render's log view, and divide your provider's daily token allowance by the typical value.

## Running a modified version?

IrisVeil is licensed under the AGPL-3.0. If you deploy a **modified** version as a network service, set `IRISVEIL_SOURCE_URL` to the public repository of your version, so the footer's **Source code** link offers your users your source. See [Contributing and License](Contributing-and-License).
