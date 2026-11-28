# Deploy SillyTavern 1.19 AI Chat and Character UI on Railway

Power-user chat UI for any LLM: characters, lorebooks, extensions, login.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/sillytavern-119-ai-chat-and-character-ui)

## About

Run SillyTavern, the open-source chat interface for power users of large language models, on Railway with a login from the first minute. Bring any model provider or your own endpoint, keep characters, lorebooks, chats and extensions on a persistent volume, and reach it from any browser.

SillyTavern is a single Node.js server: a web UI for chatting with LLMs through character cards, World Info lorebooks, group chats, presets and extensions. It stores everything in files, including your provider API keys, so a hosted copy must never be reachable without a login. Upstream's Docker setup assumes a private network. This community template runs the official `ghcr.io/sillytavern/sillytavern:1.19.0` image as an unprivileged user, forces user accounts on, creates a generated admin account before the server starts, hides account names on the login page, and keeps config, data, plugins and extensions on one Railway volume.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| SillyTavern | [baranberkay96/sillytavern-railway](https://github.com/baranberkay96/sillytavern-railway) (branch: main) (root: /services/sillytavern) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8000 | Port SillyTavern listens on (0.0.0.0). Railway's healthcheck and the public domain use it; keep 8000 unless you also change the domain's target port. |
| `ST_ADMIN_HANDLE` | - | Login handle of the admin account, generated at deploy (random so it cannot be guessed; the login page does not list accounts). a-z, 0-9 and dashes. |
| `ST_ADMIN_PASSWORD` | (secret) | Admin password (min. 12 characters), set on the first boot. Change it here and redeploy to reset it; a password changed in SillyTavern is kept until then. |
| `SILLYTAVERN_ENABLEDISCREETLOGIN` | (secret) | true hides the account list on the login page, so handles must be typed. Keep it on unless every handle is hard to guess. |
| `SILLYTAVERN_ENABLESERVERPLUGINS` | false | Server plugins run as Node code inside SillyTavern with access to all users' data and API keys. Set true only for plugins you have reviewed. |

## Configuration

- **Healthcheck:** `/login`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Tags:** sillytavern, llm, ai-chat, roleplay, character-cards · **Languages:** JavaScript, Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/sillytavern-119-ai-chat-and-character-ui)
