# Deploy Excalidraw Plus Community Edition on Railway

Self-hosted team workspace for Excalidraw with live collaboration

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/excalidraw-plus-community-edition)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/excalidraw-plus-community-edition?referralCode=1uJ_oA)

**Community Edition.** This is an independent, community-built project inspired by Excalidraw+. It is not affiliated with, endorsed by or supported by Excalidraw. If you need a robust, secure product with compliance such as SOC 2, we recommend the official [Excalidraw+](https://plus.excalidraw.com).

Excalidraw Plus Community Edition is a self-hosted team workspace around the open-source Excalidraw editor. Your team gets accounts, shared workspaces, live collaboration, comments, presentations and share links, with drawings stored and encrypted in your own Railway project. An API and an MCP server connect it to scripts and AI agents.

Hosting it means running one app service, a Postgres database and an S3-compatible bucket. The template creates and connects all three, generates the secrets for your deployment, and gives the app a public domain. The app applies its database migrations whenever it starts.

After deploying:

1. Open the app's **Deployments** tab, then the latest deployment's log, and find the line *"This instance has no administrator yet … enter the setup code …"*.
2. Open the app's domain and enter that code to create the administrator account. Until then, nobody can sign up.
3. Create a workspace and invite people from **Settings → Members**.
4. Turn on **backups** for the Postgres service. A template cannot do this for you.

Keep `ENCRYPTION_KEY` safe and never change it directly. It is the only way to read your scenes, comments and images.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Excalidraw Plus Community Edition | `ghcr.io/bzvstudio/excalidraw-plus-community-edition:1` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Excalidraw Plus Community Edition | - | The port the app listens on. The public domain and health check both use it, so leave this as it is |
| `S3_BUCKET` | Excalidraw Plus Community Edition | - | Name of the storage bucket that holds images and thumbnails. Set automatically |
| `S3_REGION` | Excalidraw Plus Community Edition | - | Region of the storage bucket. Set automatically |
| `AUTH_SECRET` | Excalidraw Plus Community Edition | (secret) | Signs session cookies and tokens. Generated for this deployment. Changing it signs everyone out |
| `S3_ENDPOINT` | Excalidraw Plus Community Edition | - | Address of the storage bucket's S3 API. Set automatically |
| `DATABASE_URL` | Excalidraw Plus Community Edition | - | Connection string for the Postgres service in this project. Set automatically |
| `ENCRYPTION_KEY` | Excalidraw Plus Community Edition | - | Encrypts scenes, comments, libraries, images and stored AI keys. Generated for this deployment. Keep it safe: losing it loses your data |
| `PUBLIC_BASE_URL` | Excalidraw Plus Community Edition | - | The app's public address, with https. After adding a custom domain, check it shows the new address, then redeploy |
| `CLIENT_IP_HEADER` | Excalidraw Plus Community Edition | - | The header holding the visitor's address, used for sign-in rate limits. Railway sets X-Real-IP, so leave this as it is |
| `S3_ACCESS_KEY_ID` | Excalidraw Plus Community Edition | - | Access key for the storage bucket. Set automatically |
| `STORAGE_PROVIDER` | Excalidraw Plus Community Edition | - | Where images are stored. s3 uses this project's bucket, and production requires it. |
| `S3_SECRET_ACCESS_KEY` | Excalidraw Plus Community Edition | (secret) | Secret key for the storage bucket. Set automatically |
| `POSTGRES_DB` | Postgres | - | Name of the database created on first start |
| `DATABASE_URL` | Postgres | - | Connection string other services use to reach this database, over the private network |
| `POSTGRES_USER` | Postgres | (secret) | Database user created on first start |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password for the database user. Generated for this deployment |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/excalidraw-plus-community-edition)
