# Deploy nonibot on Railway

Deploy and host nonibot on Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/nonibot)

## About

nonibot is an open-source, multi-purpose Discord bot paired with a web dashboard. Server admins configure features such as event logs and other per-server settings from the browser, and the bot applies them in Discord. It is built with discord.js, Next.js, Hono, and PostgreSQL in a pnpm monorepo.

Hosting nonibot means running three connected pieces: the Discord bot (a long-running Node.js process), the Next.js web dashboard, and a PostgreSQL database. The bot connects to the Discord gateway and exposes a small internal API (Hono). The dashboard calls this API with a Bearer secret to fetch guild roles, channels, emojis, and members from the bot's cache. Both services read and write settings through the same database, using Drizzle ORM migrations. You need a Discord application (bot token, OAuth2 client ID and secret) and a shared internal API secret. On Railway, the template provisions the services and Postgres, wires `DATABASE_URL` between them, and lets you set the remaining environment variables.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| web | [nonick-mc/nonibot](https://github.com/nonick-mc/nonibot) | Worker |
| bot | [nonick-mc/nonibot](https://github.com/nonick-mc/nonibot) | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `TURBO_TEAM` | web | - | Turborepo Remote Cacheのチーム名 |
| `TURBO_TOKEN` | web | (secret) | Turborepo Remote Cacheのトークン |
| `DATABASE_URL` | web | - | データベースの接続URL |
| `BETTER_AUTH_URL` | web | - | このWebサイトのURL |
| `INTERNAL_API_URL` | web | - | 内部APIのURL |
| `DISCORD_CLIENT_ID` | web | - | DiscordBotのユーザーID |
| `BETTER_AUTH_SECRET` | web | (secret) | Better Authの認証に使用するシークレット |
| `INTERNAL_API_SECRET` | web | (secret) | 内部APIのBearerトークン |
| `TURNSTILE_SECRETKEY` | web | (secret) | Cloudflare Tunstileのシークレットキー |
| `DISCORD_CLIENT_SECRET` | web | (secret) | DiscordのOAuth2シークレット |
| `DISCORD_INVITE_PERMISSION` | web | 1426734836912 | DiscordBotがサーバーに要求する権限（「サーバーを追加」ボタンからBotを導入した際に付与されます） |
| `NEXT_PUBLIC_TURNSTILE_SITE_KEY` | web | - | Cloudflare Turnstileのサイトキー |
| `TURBO_TEAM` | bot | - | Turborepo Remote Cacheのチーム名 |
| `TURBO_TOKEN` | bot | (secret) | Turborepo Remote Cacheのトークン |
| `DATABASE_URL` | bot | - | データベースの接続URL |
| `DISCORD_TOKEN` | bot | (secret) | DiscordBotのトークン |
| `INTERNAL_API_HOST` | bot | :: | 内部APIのホスト先アドレス |
| `INTERNAL_API_PORT` | bot | 3001 | 内部APIのホスト先ポート |
| `INTERNAL_API_SECRET` | bot | (secret) | 内部APIのBearerトークン |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Start command:** `pnpm web start`
- **Start command:** `pnpm bot start --register`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Bots · **Languages:** TypeScript, MDX, CSS, Dockerfile, JavaScript

[View on Railway →](https://railway.com/deploy/nonibot)
