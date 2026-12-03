# Deploy Open WebUI | Self-Hosted AI Chat (ChatGPT Alternative) on Railway

Self-hosted ChatGPT-style AI chat for OpenAI, Claude or any OpenAI API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/open-webui-or-self-hosted-ai-chat-chatgp)

## About

Open WebUI is a self-hosted AI chat app that looks and works like ChatGPT. Chat with OpenAI, Claude through OpenRouter, Groq, Gemini or any OpenAI-compatible API, upload documents and ask questions about them, and share one instance with your team. Your chats stay on a server you control.

![Open WebUI chatting with a model](https://cdn.openwebui.com/open-webui-demo.gif)

This template runs the official Open WebUI image in one Railway service with a volume. Chats, users, uploads and the document index live in SQLite on the volume, so redeploys keep them.

Out of the box, the first visitor to a new Open WebUI install becomes its admin. On a public URL a stranger could get there first. This template creates the admin account on the first boot from a generated password and closes signup.

After deploying:

1. Open the service's public URL. The first boot takes a minute or two.
2. Log in with `WEBUI_ADMIN_EMAIL` and `WEBUI_ADMIN_PASSWORD` from the Variables tab.
3. Add a model provider under Admin Panel → Settings → Connections, or set `OPENAI_API_KEY` before the first boot.
4. Start a chat.

A GitHub Action checks for new Open WebUI releases every day and smoke-tests each one before it reaches you. Railway then shows an update notice in your project, and you apply it when it suits you.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Open WebUI | [railhost/open-webui-railway](https://github.com/railhost/open-webui-railway) (branch: main) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `WEBUI_URL` | - | Public URL of the app, used in links and for sign-in providers. Set it to your own domain if you add one. |
| `OPENAI_API_KEY` | (secret) | Optional. An OpenAI API key to connect on the first boot. You can add OpenAI, OpenRouter or any OpenAI-compatible API later in Admin Panel → Settings → Connections. |
| `WEBUI_SECRET_KEY` | (secret) | Signs logins and encrypts saved API keys. Changing it signs everyone out. |
| `WEBUI_ADMIN_EMAIL` | admin@localhost | Login email for the admin account, created on the first boot. Change it later in Admin Panel → Users. |
| `WEBUI_ADMIN_PASSWORD` | (secret) | Password for the admin account. Only read on the first boot; change it later under Settings → Account. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** Shell, Python, Dockerfile

[View on Railway →](https://railway.com/deploy/open-webui-or-self-hosted-ai-chat-chatgp)
