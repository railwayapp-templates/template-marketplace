# Deploy Homelander on Railway

Telegram bot, website and resident cabinet for your building community

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/homelander)

## About

Homelander is a Telegram bot and a website for one residential community: the people of one or several houses who share common chats. It knows who the residents are, keeps the house chats in order and gives the house its own site and resident cabinet. Open source (Apache 2.0), in Ukrainian and English.

![The admin panel](https://igorrius.github.io/homelander-bot/screenshots/en/admin-overview-dark.webp)

Homelander is one Go binary with a SQLite database: this template runs the signed release image from GitHub Container Registry with a volume at `/data` and a public HTTPS domain. You need two things before you press Deploy:

1. A Telegram bot. In [@BotFather](https://t.me/BotFather): `/newbot`, then `/setprivacy` -&gt; your bot -&gt; **Disable** (otherwise the bot does not see group messages). Paste its token into `TELEGRAM_BOT_TOKEN`.
2. Your phone in international format (`+380...`) in `BOOTSTRAP_ADMIN_PHONE`: it becomes the first admin.

The secrets are generated for you, and the site's address follows the Railway domain. After the deploy, open the bot, press **Start** and share your phone: the bot answers with a link to the admin panel. Then follow [First steps](https://igorrius.github.io/homelander-bot/guide/).

Every 1.x release installs itself at night (02:00-06:00 UTC): patches and new minor versions alike. Only a new major version (2.0) needs a manual tag change: see [Upgrading](https://igorrius.github.io/homelander-bot/upgrading).

**Cost:** the first 30 days are free on Railway's trial. After that the Hobby plan ($5 a month) covers it with room to spare. The Free plan puts idle services to sleep, which stops scheduled backups, so it is not enough for a live community. Prices are Railway's: check [railway.com/pricing](https://railway.com/pricing) for current ones.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| homelander | `ghcr.io/igorrius/homelander-bot:1` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `APP_SECRET` | (secret) | Generated for you. Signs login codes and sessions. Never share it. |
| `PUBLIC_URL` | - | The site's address. Follows the service's Railway domain by itself; change it only for your own domain. |
| `TRUST_PROXY` | true | Railway's proxy passes the real client address; login rate limits rely on it. Keep true. |
| `DOCUMENTS_KEY` | - | Generated for you. Encrypts documents on the server's disk once encryption is turned on in Backups. Keep a copy in your safe. |
| `DEFAULT_LOCALE` | uk | Default language of the bot and site: uk or en. Residents can switch it themselves. |
| `TELEGRAM_UPDATES` | webhook | Telegram delivers updates to the service's public address. Keep webhook. |
| `TELEGRAM_BOT_TOKEN` | (secret) | Bot token from @BotFather (/newbot). Turn privacy mode off first: /setprivacy -> your bot -> Disable. |
| `DEFAULT_PHONE_REGION` | UA | Country code (ISO, e.g. UA, PL) used to read phone numbers typed without +country code. |
| `BOOTSTRAP_ADMIN_PHONE` | - | Your phone in international format, e.g. +380501234567. This number becomes the first admin; used only until an admin exists. |
| `TELEGRAM_WEBHOOK_SECRET` | (secret) | Generated for you. Telegram sends it back with every update to prove the call is genuine. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Bots

[View on Railway →](https://railway.com/deploy/homelander)
