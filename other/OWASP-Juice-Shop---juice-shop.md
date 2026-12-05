# Deploy OWASP Juice Shop on Railway

Deliberately insecure web app for security training, CTFs and pentesting

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/juice-shop)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/juice-shop?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=juice-shop)

[OWASP Juice Shop](https://github.com/juice-shop/juice-shop) is probably the most modern and sophisticated insecure web application. It is a fake online juice store with more than 100 hacking challenges built in, covering the whole OWASP Top Ten and much more: SQL injection, XSS, broken authentication, insecure deserialization, JWT forgery, SSRF, prompt injection against an AI chatbot and others. A score board tracks what you have solved. This template runs the official Juice Shop 20.4.0 image on Railway as one small service, with variables for CTF events and the chatbot challenges.

**Juice Shop is deliberately vulnerable.** Use it for training, workshops and CTFs only. Never put real data, real passwords or real payment details into it, and delete the service when your session is over.

This is a community template, not made or supported by the OWASP Foundation.

Open your Railway domain and start hacking. Nothing else is needed: the shop, its SQLite database and all challenges live in one container.

**Find the score board:** it is hidden on purpose. Finding it is the first challenge.

**Progress resets on restart.** Juice Shop rebuilds its database on every boot, by design, so a redeploy or restart starts the shop fresh. Your solved challenges are kept in your browser and restored automatically when you come back, and the score board can export a continue code to restore them by hand.

**Run a CTF:** set `NODE_ENV=ctf`. The shop then shows a flag code each time a challenge is solved, hides hints and turns every challenge on. Set `CTF_KEY` to your own secret and use the same key in [juice-shop-ctf-cli](https://github.com/juice-shop/juice-shop-ctf) to set up CTFd or FBCTF, and point `SOLUTIONS_WEBHOOK` at a URL that should hear about each solve.

**Chatbot challenges:** the shop's AI assistant needs an OpenAI-compatible LLM. Set `LLM_API_URL` (for example `https://openrouter.ai/api/v1`), `LLM_API_KEY` and `LLM_MODEL`. Without them the chatbot stays offline and the rest of the shop works as usual.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| juice-shop | [two-workspaces/juice-shop](https://github.com/two-workspaces/juice-shop) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3000 | Port Juice Shop listens on. Do not change. |
| `CTF_KEY` | - | Optional. Secret used to generate CTF flag codes (with NODE_ENV=ctf). Use the same key in juice-shop-ctf-cli. Empty uses upstream's public default. |
| `BASE_URL` | - | Public URL of the shop, used in links it generates (CSAF advisories). |
| `NODE_ENV` | - | Optional. Config profile: empty for the standard shop, `ctf` for capture-the-flag events (flag codes in notifications, no hints, all challenges on), `tutorial` (only tutorial challenges), `quiet` (no notifications), or another file from upstream's config folder. |
| `LLM_MODEL` | - | Optional. Model name for the chatbot, e.g. an OpenRouter model id. Empty uses upstream's default (gemma4:e4b for a local Ollama). |
| `LLM_API_KEY` | (secret) | Optional. API key for LLM_API_URL. |
| `LLM_API_URL` | - | Optional. OpenAI-compatible API URL for the chatbot challenges, e.g. https://openrouter.ai/api/v1. Empty keeps the chatbot offline. |
| `SAFETY_MODE` | - | Optional. `auto` (default) disables the challenges that can hang or crash the server, as upstream does in Docker. `disabled` turns them all on; `enabled` also disables Windows-only ones. |
| `SOLUTIONS_WEBHOOK` | - | Optional. URL that gets a POST each time a challenge is solved, e.g. for a scoreboard or CTF platform. |

## Configuration

- **Healthcheck:** `/rest/admin/application-version`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other · **Languages:** Dockerfile

[View on Railway →](https://railway.com/deploy/juice-shop)
