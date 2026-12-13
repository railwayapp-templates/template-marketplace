# Deploy OpenMausBot on Railway

OpenMausBot AI bot team with Claude Code and Codex, email sign-in

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openmausbot-3)

## About

[OpenMausBot](https://github.com/milind-soni/OpenMausBot) is a chat app where every chat is an AI bot with its own engine, personality and tools: Claude Code, Codex, OpenCode or any OpenAI-compatible model, with routines, approval cards and a browser per bot. This template runs the OpenMausBot server on Railway, so your bots keep working while your laptop is closed.

The template builds the official server image (`ghcr.io/milind-soni/openmausbot`, pinned to v0.1.204) with Claude Code and Codex already installed, and keeps everything on one volume at `/data`: bots, chats, engine sign-ins and settings.

You sign in with your email. Enter it at deploy (`OMB_SIGNIN_EMAILS`), open `OMB_PUBLIC_URL`, and OpenMausBot sends you a code. The code comes from OpenMausBot's own account service, which matters here because Railway blocks outgoing mail on the Hobby plan. Nobody outside the list can sign in. The first start also writes a one-time sign-in link to the deploy logs (valid for 24 hours, usable once) in case the email doesn't arrive.

The OpenMausBot server only listens inside its container, so the image adds Caddy as the way in: Railway's domain reaches Caddy, and Caddy hands each request to the server's socket with the visitor's real address, which the sign-in lockout counts per address.

One tradeoff you should know about. On your own server OpenMausBot puts each bot in a bubblewrap sandbox. Railway containers don't allow the user namespaces that needs, so here the bots run next to the server and could read its settings and saved keys. The server says so in its logs ("bot box: off"). For your own bots and a team you trust that's fine; don't hand admin access to people you wouldn't give the keys to. It also means a bot's Bot API key has to be set to act as you (Bot settings, Access), because OpenMausBot refuses outside calls to a bot it can't confine.

Before publishing I tested it on Railway: the health endpoint answered through Caddy, the API refused requests without a session (403), the link from the deploy logs signed in and was refused when used a second time (401), and the signed-in API answered. With an OpenRouter key and `openai/gpt-5-mini`, the default bot answered a Bot API message in about 5 seconds. After a redeploy the session still worked and no second link was printed. Idle, the server used about 0.25 GB of RAM. OpenMausBot's own numbers are about 1 GB for the server once it's busy and about 700 MB more for each bot that's working, so a few bots active at once means roughly 2 to 4 GB.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| OpenMausBot | [dektionstudio/railway-template-images](https://github.com/dektionstudio/railway-template-images) (root: /openmausbot) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port Railway routes to (Caddy in front of the server) |
| `OMB_PUBLIC_URL` | - | Open this and sign in with your email |
| `OMB_SIGNIN_EMAILS` | - | Your email (admin). You sign in with a code sent to it. Comma-separate more, or @yourcompany.com for a whole domain |
| `OMB_WEBHOOK_PUBLIC_URL` | - | Base URL for routine webhooks |
| `OMB_SIGNIN_MEMBER_EMAILS` | - | Emails that get chat and approvals only, comma-separated |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Tags:** openmausbot, ai-agents, claude-code, codex, bots · **Languages:** Shell, Dockerfile, JavaScript, TypeScript

[View on Railway →](https://railway.com/deploy/openmausbot-3)
