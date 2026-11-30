# Deploy OpenMausBot | Open-Source AI Bot Team on Claude Code & Codex on Railway

AI bot team chat on your Claude Code and Codex logins, with a browser

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openmausbot)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/openmausbot?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=openmausbot)

[OpenMausBot](https://github.com/milind-soni/OpenMausBot) is an open-source alternative to Grok Bot: a chat app where you build a team of AI bots. Each bot runs on a real agent CLI (Claude Code or Codex) with your own subscription, and gets its own model, memory, skills, connected apps and a browser it can drive. Bots talk to each other in rooms, run routines on a schedule and answer webhooks. This template runs the official server image always-on, so your bots keep working with every laptop closed.

One service and one volume, no database. The official `ghcr.io/milind-soni/openmausbot` image (pinned to a release) runs the server, the web app and a bundled Chrome for the bots' browser. The server only listens on loopback, which is its owner trust, so this template puts a Caddy edge in the same container on Railway's port, as upstream's Docker stack does in a sidecar. Caddy forwards the real client address and streams events unbuffered; it adds no password of its own.

Sign-in is OpenMausBot's own. The emails you set in `OMB_SIGNIN_EMAILS` sign in at `/pair` with a one-time code from OpenMausBot's account service, so no mail server is needed. Everything else answers only to a signed-in session.

Everything lives on the volume at `/data`: bots, chats, memory, engine logins and settings survive redeploys.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| OpenMausBot | `ghcr.io/two-workspaces/openmausbot:7db2a26` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8790 | Port of the web edge Railway routes to. Do not change. |
| `OMB_PUBLIC_URL` | - | Public address used in pairing links. Change it to https://your-domain after adding a custom domain. |
| `OMB_SIGNIN_EMAILS` | - | Your email address (comma-separate several, or @yourcompany.com for a whole domain). They sign in at /pair with an emailed code and get full access. |
| `OMB_WEBHOOK_PUBLIC_URL` | - | Address printed in webhook URLs (/hooks/...). Keep it equal to OMB_PUBLIC_URL. |
| `OMB_SIGNIN_MEMBER_EMAILS` | - | Optional. Emails that may sign in for chat and approvals only, without settings or keys. |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/openmausbot)
