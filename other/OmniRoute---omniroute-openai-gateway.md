# Deploy OmniRoute on Railway

One OpenAI-compatible endpoint for every model provider, with fallbacks.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/omniroute-openai-gateway)

## About

![OmniRoute logo](https://cdn.jsdelivr.net/gh/selfhst/icons/svg/omniroute.svg)

OmniRoute is an open source **AI gateway** that puts one OpenAI-compatible `/v1` endpoint in front of every model provider you use. You connect your own accounts for OpenAI, Anthropic, Google Gemini, DeepSeek, Groq, OpenRouter, local Ollama and hundreds of others, then point every app, SDK and coding agent at a single URL. OmniRoute picks the provider, falls back automatically when one is rate-limited or down, translates between OpenAI, Anthropic and Gemini request formats, and tracks tokens and cost per key. It is MIT-licensed, has about 86,800 GitHub stars, and works with Claude Code, Codex, Cursor, Cline and other tools that accept a custom base URL. This template runs the official Docker image on Railway with a persistent volume for its SQLite database, so your providers, keys and usage history survive redeploys. Hosting costs about $5–15/month on Railway; you pay providers directly for tokens.

---

Every model vendor has its own SDK, auth header, error format, rate limits and billing page. Once an app or a team uses more than one, that sprawl turns into duplicated keys, hand-written retries and no clear view of spend. A gateway moves all of that into one place.

**One endpoint, many providers.** Any client that speaks the OpenAI API can call OmniRoute. Model names choose the route, so switching from one provider to another is a config change in the dashboard, not a code change.

**Combos and fallbacks.** OmniRoute's combos are ordered chains of models. If the first provider returns a rate-limit or server error, the request moves to the next one, so long agent runs keep going. Quota-aware scheduling spreads load across accounts before they hit their limits.

**Format translation.** OmniRoute converts between OpenAI, Anthropic and Gemini formats, which lets tools built for one vendor talk to models from another.

**Token compression.** OmniRoute can compress prompts and tool output before they reach the model, which the project says cuts token use on long coding sessions. It's optional and set per route.

**Bring your own keys.** A fresh gateway has no providers. You add the accounts you're entitled to use, and each provider's own limits and terms still apply. Credentials are encrypted in the database with `API_KEY_SECRET`.

**Locked by default.** `REQUIRE_API_KEY=true` rejects any `/v1` request without a gateway key you issue, and stored key values stay masked in the dashboard. Change the initial password after your first login.

Typical cost: **~$5–15/month** on Railway for one service and its volume, depending on traffic. The heap is capped at 2 GB by `OMNIROUTE_MEMORY_MB`. Token costs are billed by each provider at their normal rates, with no gateway markup.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| omniroute | `diegosouzapw/omniroute` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `HOST` | 0.0.0.0 | Address the server binds to; 0.0.0.0 lets Railway reach it. |
| `PORT` | 20128 | Port OmniRoute listens on; it must match the domain's target port. |
| `BASE_URL` | - | Public address of OmniRoute used by the server. Change it for a custom domain. |
| `DATA_DIR` | /app/data | Folder on the volume for the database, backups and logs. |
| `HOSTNAME` | 0.0.0.0 | Address the Next.js server binds to inside the container. |
| `NODE_ENV` | production | Runs OmniRoute in production mode. |
| `JWT_SECRET` | (secret) | Generated key that signs dashboard sessions. Keep it unchanged. |
| `API_KEY_SECRET` | (secret) | Generated key that encrypts the gateway API keys you create. |
| `MACHINE_ID_SALT` | - | Generated value that makes this instance's ID unique. Leave it unchanged. |
| `REQUIRE_API_KEY` | (secret) | Every /v1 request must carry one of your API keys. |
| `INITIAL_PASSWORD` | (secret) | Generated dashboard password for the first sign-in; copy it from here. |
| `AUTH_COOKIE_SECURE` | true | Sends the login cookie over HTTPS only. |
| `OMNIROUTE_MEMORY_MB` | 2048 | Memory limit for the Node.js process, in MB. |
| `ALLOW_API_KEY_REVEAL` | (secret) | Keeps API keys hidden in the dashboard after you create them. |
| `NEXT_PUBLIC_BASE_URL` | - | Public address the dashboard uses in the browser; keep it equal to BASE_URL. |
| `DISABLE_SQLITE_AUTO_BACKUP` | false | Keeps the automatic database backup taken before each upgrade. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/omniroute-openai-gateway)
