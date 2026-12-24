# Deploy Multica with File Storage [Dec 26'] on Railway

Multiplayer AI kanban. Perfect for teams that uses several coding tools.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/multica-with-file-storage-dec-26)

## About

Multica is a team workspace for AI coding agents. Teams can track issues, assign work to agents, and review progress from one board. Connect tools such as Codex, Claude Code, or Cursor through a Multica daemon running on a machine you control. This template hosts the web app and API with persistent, S3-compatible file storage.

The template deploys Multica's web app and API, a Caddy gateway, PostgreSQL with pgvector, and SeaweedFS. Railway provides the public HTTPS URL for the gateway. The web app, API, database, and object storage communicate through Railway's private network. PostgreSQL and SeaweedFS have separate persistent volumes for workspace data and attachments. Railway generates the database password, S3 secret, and session signing key during deployment.

1. Enter your email in `backend.ALLOWED_EMAILS` and deploy the template.
2. Open the `gateway` service's public URL and request a sign-in code.
3. Retrieve the six-digit login code, enter it on the Multica sign-in page, and create your workspace.

### Retrieve the login code (**IMPORTANT**)

After requesting the code in Multica, open your Railway project and select.
**backend → Deployments → latest active deployment → Deploy Logs**

Search for `Verification code for` and find the newest entry for the email address you entered in Multica. Use the six digits at the end of that line.


**OR (through railway CLI)**
From a terminal linked to the same Railway project and environment, you can also run:

```bash
railway logs --service backend --since 10m | grep -F 'Verification code for'
```

The default deployment writes sign-in codes to the backend logs. If you configure SMTP or Resend, check your inbox for the code. If the code expires, request a new one and use the newest entry.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| frontend | `ghcr.io/multica-ai/multica-web:v0.17.1` | Worker |
| postgres | `pgvector/pgvector:pg17` | Database |
| backend | `ghcr.io/multica-ai/multica-backend:v0.17.1` | Worker |
| blob | `chrislusf/seaweedfs:4.59` | Database |
| gateway | `caddy:2.11.2-alpine` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | frontend | 3000 | Internal HTTP port where the Multica web server listens. |
| `HOSTNAME` | frontend | 0.0.0.0 | Bind address for the Multica web server. The default lets the gateway reach it over the private network. |
| `REMOTE_API_URL` | frontend | - | Private Multica API URL the web server uses to forward requests. |
| `POSTGRES_DB` | postgres | multica | Database PostgreSQL creates for Multica during initial setup. |
| `POSTGRES_USER` | postgres | (secret) | Database user PostgreSQL creates for the Multica API. |
| `POSTGRES_PASSWORD` | postgres | (secret) | Railway generates this password for the database user. Multica references it in DATABASE_URL. |
| `PORT` | backend | 8080 | Internal HTTP port where the Multica API listens. |
| `APP_ENV` | backend | production | Runs the Multica API in production mode. |
| `S3_BUCKET` | backend | - | SeaweedFS bucket where Multica stores attachments. |
| `S3_REGION` | backend | us-east-1 | Region sent by the S3 client when signing requests. This is independent of Railway's deployment region. |
| `JWT_SECRET` | backend | (secret) | Railway generates this secret to sign Multica session tokens. Changing it invalidates existing sessions. |
| `ALLOW_SIGNUP` | backend | false | Controls open registration. The template disables it and allows addresses listed in ALLOWED_EMAILS. |
| `DATABASE_URL` | backend | - | Private PostgreSQL connection URL using the password generated for this deployment. |
| `DO_NOT_TRACK` | backend | true | Disables Multica self-hosted telemetry when set to true. |
| `ALLOWED_EMAILS` | backend | - | Enter the email address for your first Multica account. Separate multiple addresses with commas. |
| `FRONTEND_ORIGIN` | backend | - | Public HTTPS origin used for browser requests, cookies, and invitation links. |
| `MULTICA_APP_URL` | backend | - | Public Multica web URL used for sign-in and links that open the app. |
| `AWS_ENDPOINT_URL` | backend | - | Private URL of the SeaweedFS S3 API on port 8333. |
| `AWS_ACCESS_KEY_ID` | backend | - | Uses the S3 access key ID from the SeaweedFS service. |
| `S3_USE_PATH_STYLE` | backend | true | Puts the bucket name in the S3 request path, as used by this SeaweedFS endpoint. |
| `MULTICA_PUBLIC_URL` | backend | - | Public API URL the daemon and webhooks use. It points to the HTTPS gateway. |
| `ACCESS_ALLOWED_EMAILS` | backend | - | Restricts sign-in and API access to the email addresses listed in ALLOWED_EMAILS. |
| `AWS_SECRET_ACCESS_KEY` | backend | (secret) | Uses the S3 secret key generated for the SeaweedFS service. |
| `ATTACHMENT_DOWNLOAD_MODE` | backend | proxy | Serves downloads through the Multica API so the SeaweedFS endpoint stays private. |
| `S3_BUCKET` | blob | multica-attachments | Bucket SeaweedFS creates at startup for Multica attachments. |
| `AWS_ACCESS_KEY_ID` | blob | multica | S3 access key ID used by Multica to authenticate to SeaweedFS. |
| `AWS_SECRET_ACCESS_KEY` | blob | (secret) | Railway generates this S3 secret for Multica to authenticate to SeaweedFS. |
| `PORT` | gateway | 8081 | Caddy's internal HTTP port. Railway terminates HTTPS and forwards requests to this port. |
| `CADDYFILE` | gateway | {
  auto_https off
  admin off
}

:8081 {
  @backend path /ws /ws/* /collab /api/daemon/ws /health /readyz /healthz
  handle @backend {
    reverse_proxy backend.railway.internal:8080 {
      header_up X-Forwarded-Proto https
      flush_interval -1
    }
  }

  @auth {
    method POST
    path /auth/*
  }
  handle @auth {
    reverse_proxy backend.railway.internal:8080 {
      header_up X-Forwarded-Proto https
    }
  }

  handle {
    reverse_proxy frontend.railway.internal:3000 {
      header_up X-Forwarded-Proto https
    }
  }
}
 | Caddy configuration that routes web pages to the frontend and WebSockets, sign-in, and health checks to the API. |

## Configuration

- **Healthcheck:** `/login`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/readyz`
- **Start command:** `/entrypoint.sh mini -dir=/data -admin.ui=false -webdav=false`
- **Volume:** `/data`
- **Start command:** `/bin/sh -c 'printf "%s" "$CADDYFILE" > /tmp/multica.Caddyfile && exec caddy run --config /tmp/multica.Caddyfile --adapter caddyfile'`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/multica-with-file-storage-dec-26)
