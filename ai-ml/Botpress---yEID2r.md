# Deploy Botpress on Railway

Botpress is the ultimate platform for building next-generation chatbots.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/yEID2r)

## About

Botpress is an open-source chatbot builder with a visual flow editor, built-in natural language understanding (NLU), a content manager and an embeddable webchat. This template deploys Botpress v12, the self-hosted open-source edition, so you can design, train and run conversational bots on your own infrastructure.

This template runs Botpress v12 together with a Postgres database. Your bots, users, conversations and settings are stored in Postgres, so they survive restarts and redeploys. A public URL is generated automatically and Botpress is pre-configured to use it, so webchat and channel links work out of the box. A health check makes sure each deploy is really up before it goes live.

After deploying:

1. Open the public URL of the Botpress service.
2. **Create your admin account right away.** The first person to open the URL becomes the administrator.
3. Create a bot and open it in the Studio.

Upgrading from an older version of this template? Bots there were stored inside the container. Export them from the admin panel first, then deploy this template and import them.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Botpress | `botpress/server:v12_31_10` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | Botpress | 3000 | - |
| `BPFS_STORAGE` | Botpress | database | - |
| `BP_PRODUCTION` | Botpress | true | - |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "PORT=8000 ./duckling & exec ./bp"`
- **Healthcheck:** `/status`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/botpress/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/yEID2r)
