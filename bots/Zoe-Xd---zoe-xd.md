# Deploy Zoe-Xd on Railway

Zoe-XD is a powerful multi-device WhatsApp bot built with Node.js

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/zoe-xd)

## About

**Zoe-XD WhatsApp Bot is a fast, reliable, and easy-to-use multi-device WhatsApp bot. It supports automation, messaging, and interaction across multiple devices. Fully maintained and regularly updated, Zoe-XD ensures smooth performance, quick responses, and a user-friendly experience for managing WhatsApp tasks efficiently.**

---

Hosting Zoe-XD on Railway is straightforward and beginner-friendly. You’ll need to fork the repository, generate a WhatsApp session ID, and configure environment variables such as bot handlers, session credentials, and API keys. Railway handles server setup, deployment, and scaling, so you can run the bot continuously without managing infrastructure. Once deployed, Zoe-XD connects to WhatsApp, enabling multi-device support and real-time messaging. Updates and maintenance are easy, allowing you to keep the bot functional with minimal effort while leveraging Railway’s reliable cloud infrastructure.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Zoe | [Xirtexe/Zoe](https://github.com/Xirtexe/Zoe) | Worker |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `MODE` | private | Defines Zoe's operating mode. Use private to restrict access or public to allow everyone to use the bot. |
| `SUDO` | your_number | Comma-separated WhatsApp phone numbers authorized to access Zoe's owner-level commands. Include country codes without the plus sign. |
| `HANDLER` | . | Sets the command prefix used to trigger Zoe commands. Default: dot (.). |
| `SESSION` | your_session_id | WhatsApp session ID used to authenticate and connect Zoe to your WhatsApp account. Keep this value private. |

## Configuration

- **Start command:** `npm start`
- **Healthcheck:** `/`

**Category:** Bots · **Languages:** JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/zoe-xd)
