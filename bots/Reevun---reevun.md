# Deploy Reevun on Railway

Reevun is an open-source Discord bot for GTA RP, with PostgreSQL.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/reevun)

## About

Reevun is an open-source Discord bot for GTA RP communities. It handles recruitment applications, private support tickets, ranks, member profiles, and AFK tracking. Server owners and Discord administrators can configure channels, roles, and forms directly in Discord with `/settings`.

This template creates two services in your Railway project: the Reevun bot and a PostgreSQL database with persistent storage. The bot is built from the public GitHub repository using its Dockerfile. The template supplies the database connection automatically.

Create your own Discord application, enable Server Members Intent, and install the bot in your server with the `bot` and `applications.commands` scopes. Enter your bot token and Application ID when you deploy. Reevun creates its database tables and registers its slash commands on startup. When the bot is online, run `/ping` to check the connection, then open `/settings` to configure your server.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| App | [kanyor/reevun](https://github.com/kanyor/reevun) | Worker |
| DataBase | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | App | - | The HTTP port for the health check endpoint. Defaults to 8080. Leave it unset if your hosting provider sets it automatically. |
| `DATABASE_URL` | App | - | The PostgreSQL connection URL. Reevun uses it to store server settings, applications, and member data. |
| `DISCORD_TOKEN` | App | (secret) | The bot token from the Bot tab of your application in the Discord Developer Portal. Keep this value private. |
| `DISCORD_CLIENT_ID` | App | - | Your Discord application's Application ID, found under General Information in the Discord Developer Portal. Reevun uses it to register slash commands for your bot. |
| `POSTGRES_DB` | DataBase | railway | Default database created when image is started. |
| `DATABASE_URL` | DataBase | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | DataBase | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | DataBase | (secret) | Password to connect to DB |

## Configuration

- **Volume:** `/var/lib/postgresql/data`

**Category:** Bots · **Languages:** JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/reevun)
