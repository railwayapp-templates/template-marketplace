# Deploy Heirloom on Railway

A private family tree app with sharing

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/heirloom)

## About

Heirloom is a private, self-hosted family tree app. Build your tree, attach photos and documents, cite sources, and share it with family members you invite. Everyone signs in with Google; nobody else can see it. It imports and exports GEDCOM, so your research moves in and out of other genealogy software.

This template runs Heirloom's release image from GitHub Container Registry alongside a PostgreSQL database. Photos and other media are stored on a volume mounted at `/data`, so they survive redeploys. Before deploying, create a Google OAuth web client and enter its ID and secret, plus your own Google address, which becomes the first admin. After deploying, add your Railway domain's callback URL to the Google client, sign in, and invite family from the Members page.

To move to a newer release line, back up the database and the `/data` volume, then change the image tag in the service's Source settings (for example from `1.4` to `1.5`) and redeploy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Heirloom | `ghcr.io/goombario/heirloom:1.4` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Name of the database Heirloom uses. |
| `DATABASE_URL` | Postgres | - | Private connection string the Heirloom service reads. Leave as is. |
| `POSTGRES_USER` | Postgres | (secret) | Name of the database superuser. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password, generated for you. Leave as is. |
| `PORT` | Heirloom | 3000 | Port the app listens on inside the container. Keep 3000; the domain points at it. |
| `DATA_DIR` | Heirloom | /data | Folder for photos and other media, on the attached volume. Keep /data. |
| `AUTH_SECRET` | Heirloom | (secret) | Generated for you. Keep it stable: changing it signs everyone out. |
| `DATABASE_URL` | Heirloom | - | Connection string for this template's Postgres service. Leave as is. |
| `NEXTAUTH_URL` | Heirloom | - | Your app's public address. It defaults to the Railway domain; change it if you add a custom domain. |
| `AUTH_GOOGLE_ID` | Heirloom | - | Client ID of your Google OAuth client. Create it in Google Cloud Console; see "Google OAuth client" in SELF_HOSTING.md. After deploying, add https://YOUR-DOMAIN/api/auth/callback/google as an authorized redirect URI, or sign-in will fail. |
| `AUTH_TRUST_HOST` | Heirloom | true | Lets sign-in trust Railway's proxy. Keep true. |
| `AUTH_GOOGLE_SECRET` | Heirloom | (secret) | Client secret of the same Google OAuth client. |
| `AUTH_BOOTSTRAP_EMAIL` | Heirloom | - | The Google address of the first admin. That account is made admin on its first sign-in. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/desktop`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/heirloom)
