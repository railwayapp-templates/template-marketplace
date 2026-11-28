# Deploy SparkyFitness (w/ MCP) on Railway

MyFitnessPal style tracker: calories, workouts, water, weight, AI and MCP

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/sparkyfitness-w-mcp)

## About

SparkyFitness is a self-hosted fitness and nutrition tracker in the spirit of
MyFitnessPal. Log food with barcode and photo recognition, track workouts,
water intake, body measurements and progress photos, set goals, and chat with
Sparky, its built-in AI assistant. It also ships an MCP endpoint, so AI
assistants like Claude can read and write your fitness data with your
permission.

This template deploys SparkyFitness v1.12.1 as three services: a Postgres 18
database, the API server, and the web app served by nginx. Only the web app
is public. The API server and the database stay on Railway's private network,
and the web app re-resolves the server's private address every 30 seconds,
so it keeps working across server redeploys. The database and the server
both get persistent volumes, so your data, uploaded photos and in-app backups
survive redeploys. All secrets (database passwords, session signing key, data
encryption key, your owner password) are generated at deploy time.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| sparkyfitness-db | `postgres:18.7-alpine` | Database |
| sparkyfitness | `codewithcj/sparkyfitness:v1.12.1` | Web service |
| sparkyfitness-server | `codewithcj/sparkyfitness_server:v1.12.1` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | sparkyfitness-db | sparkyfitness_db | - |
| `POSTGRES_USER` | sparkyfitness-db | (secret) | - |
| `POSTGRES_PASSWORD` | sparkyfitness-db | (secret) | - |
| `PORT` | sparkyfitness | 80 | - |
| `NGINX_LISTEN_PORT` | sparkyfitness | 80; listen [::]:80 | - |
| `SPARKY_FITNESS_SERVER_PORT` | sparkyfitness | 3010 | - |
| `TZ` | sparkyfitness-server | Etc/UTC | - |
| `PORT` | sparkyfitness-server | 3010 | - |
| `NODE_ENV` | sparkyfitness-server | production | - |
| `BETTER_AUTH_SECRET` | sparkyfitness-server | (secret) | Signs sessions and encrypts 2FA. Never change after users enable 2FA. |
| `SPARKY_FITNESS_DB_PORT` | sparkyfitness-server | 5432 | - |
| `SPARKY_FITNESS_DB_USER` | sparkyfitness-server | (secret) | - |
| `SPARKY_FITNESS_LOG_LEVEL` | sparkyfitness-server | INFO | - |
| `SPARKY_FITNESS_ADMIN_EMAIL` | sparkyfitness-server | - | Promoted to admin on every boot. Defaults to the owner email. |
| `SPARKY_FITNESS_APP_DB_USER` | sparkyfitness-server | (secret) | - |
| `SPARKY_FITNESS_DB_PASSWORD` | sparkyfitness-server | (secret) | - |
| `SPARKY_FITNESS_OWNER_EMAIL` | sparkyfitness-server | - | Your login email. The owner account is created with it on first boot, and it is promoted to admin. |
| `SPARKY_FITNESS_SERVER_PORT` | sparkyfitness-server | 3010 | - |
| `SPARKY_FITNESS_DISABLE_SIGNUP` | sparkyfitness-server | true | Closes public sign-up. The owner is created on first boot, so leave this true on a public URL. |
| `SPARKY_FITNESS_OWNER_PASSWORD` | sparkyfitness-server | (secret) | Owner password, generated. Read it from this service's Variables tab after deploy. |
| `SPARKY_FITNESS_APP_DB_PASSWORD` | sparkyfitness-server | (secret) | - |
| `SPARKY_FITNESS_FORCE_EMAIL_LOGIN` | sparkyfitness-server | (secret) | - |
| `SPARKY_FITNESS_API_ENCRYPTION_KEY` | sparkyfitness-server | - | 64 hex chars. Encrypts stored third-party API credentials. |
| `SPARKY_FITNESS_TRUSTED_PROXY_HOPS` | sparkyfitness-server | 2 | Railway edge + bundled nginx. Lets sign-in rate limits key on the real client IP. |
| `SPARKY_FITNESS_CUSTOM_BACKUP_DIRECTORY` | sparkyfitness-server | /data/backup | - |
| `SPARKY_FITNESS_CUSTOM_UPLOADS_DIRECTORY` | sparkyfitness-server | /data/uploads | - |

## Configuration

- **Volume:** `/var/lib/postgresql`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `sh -c 'if [ -n "$SPARKY_FITNESS_OWNER_EMAIL" ] && [ -n "$SPARKY_FITNESS_OWNER_PASSWORD" ] && [ ! -f /data/.owner-bootstrapped ]; then echo "[owner-bootstrap] creating owner account on a private port"; SPARKY_FITNESS_DISABLE_SIGNUP=false SPARKY_FITNESS_SERVER_PORT=3011 node --import tsx index.ts & P=$!; i=0; until curl -sf http://127.0.0.1:3011/api/health >/dev/null 2>&1; do i=$((i+1)); if [ $i -gt 150 ]; then break; fi; sleep 2; done; B=$(node -e "process.stdout.write(JSON.stringify({email:process.env.SPARKY_FITNESS_OWNER_EMAIL,password:process.env.SPARKY_FITNESS_OWNER_PASSWORD,name:process.env.SPARKY_FITNESS_OWNER_EMAIL.split(String.fromCharCode(64))[0]}))"); C=$(curl -s -o /tmp/owner-signup.json -w "%{http_code}" -X POST http://127.0.0.1:3011/api/auth/sign-up/email -H "Content-Type: application/json" -H "Origin: $SPARKY_FITNESS_FRONTEND_URL" --data "$B"); if [ "$C" = 200 ] || grep -qi "already exists" /tmp/owner-signup.json; then mkdir -p /data && touch /data/.owner-bootstrapped; echo "[owner-bootstrap] owner ready (HTTP $C)"; else echo "[owner-bootstrap] sign-up failed (HTTP $C), retrying next boot"; fi; rm -f /tmp/owner-signup.json; kill $P; wait $P; fi; exec node --import tsx index.ts'`
- **Healthcheck:** `/api/health`
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/sparkyfitness-w-mcp)
