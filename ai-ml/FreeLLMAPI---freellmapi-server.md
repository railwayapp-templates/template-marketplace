# Deploy FreeLLMAPI on Railway

FreeLLM API router, OpenAI-style

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/freellmapi-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/freellmapi-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=freellmapi-server)

[FreeLLMAPI](https://github.com/tashfeenahmed/freellmapi) puts the free tiers of many LLM providers behind one OpenAI-compatible `/v1` endpoint. You add your own provider keys, and its router picks an available model for each request and falls over to the next one when a provider hits its limit. This template runs it on Railway with your login created in advance and a volume that keeps your data across redeploys.

This is a community template, not made or supported by the FreeLLMAPI project.

A new FreeLLMAPI install normally opens a first-run setup page, guarded on a public address by a one-time code from the logs. This template creates your account from `ADMIN_EMAIL` and `ADMIN_PASSWORD` before the server starts listening, so there is no setup page to claim and no code to find. Your database and encrypted keys sit on a volume at `/app/server/data`, so a redeploy or a new variable doesn't wipe them.

After deploying, open the service's domain and sign in. Add provider keys on the **Keys** page, then copy the unified API key from that page's header. Point any OpenAI-compatible client at `https://‹your-domain›/v1` with that key.

**Please read before relying on it.** Upstream describes the project as single-user and "for personal experimentation and learning, not production". Free tiers can change or vanish, so answers can slow down or stop. Use your own keys, and check each provider's terms; upstream publishes a [provider-by-provider review](https://github.com/tashfeenahmed/freellmapi/blob/main/docs/en/architecture/00-high-level-index.md#terms-of-service-review). This deploy has a public address, so keep the password and unified key private.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| FreeLLMAPI | [two-workspaces/freellmapi](https://github.com/two-workspaces/freellmapi) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3001 | Port the API and dashboard listen on. |
| `ADMIN_EMAIL` | admin@example.com | Email for the dashboard login. Created on first boot only. |
| `TRUST_PROXY` | 2 | Railway puts two proxies in front (its edge and an internal hop), so 2 lets rate limits and the request log see each client's real address. |
| `ADMIN_PASSWORD` | (secret) | Password for the dashboard login, at least 8 characters. Created on first boot only; change it in the dashboard later. |
| `ENCRYPTION_KEY` | - | Encrypts your stored provider keys. Don't change it after first boot: saved keys can't be read without it. |
| `FREEAPI_CONFIG_JSON` | - | Creates the login above before the server opens, so nobody can claim a new deploy. You can add provider keys and routing here too. |

## Configuration

- **Healthcheck:** `/api/ping`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/server/data`

**Category:** AI/ML · **Languages:** Dockerfile

[View on Railway →](https://railway.com/deploy/freellmapi-server)
