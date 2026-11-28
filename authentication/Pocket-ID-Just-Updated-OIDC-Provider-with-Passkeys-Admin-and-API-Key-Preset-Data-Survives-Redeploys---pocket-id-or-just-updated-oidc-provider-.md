# Deploy Pocket ID | (Just Updated) OIDC Provider with Passkeys, Admin and API Key Preset, Data Survives Redeploys on Railway

Pocket ID OIDC provider: passkey login, API key and admin preset

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/pocket-id-or-just-updated-oidc-provider-)

## About

**Built for an LLM agent to deploy and use.** There is no setup page to open and nothing to type into the deploy form: the admin account is created on first boot, the API key and encryption key are generated, and the contract below lists every address, variable name and one script that registers an OIDC client and exchanges it for a token.

Pocket ID is an open source OpenID Connect (OIDC) identity provider that signs users in with passkeys, so there are no passwords to store. Your apps use it as their single sign-on server: Grafana, Portainer, Immich, Gitea and anything else that speaks OIDC. It is a single Go binary with a SQLite database and uses little memory.

This template runs one service: the official `ghcr.io/pocket-id/pocket-id` v2.19.2 image, pinned by digest, with a volume on `/app/data`. The volume holds the SQLite database, the signing keys and uploaded logos, so users, passkeys and OIDC clients survive redeploys. `ENCRYPTION_KEY` is generated once and kept as a variable, so the data stays readable after a redeploy.

Pocket ID's own first-run page makes whoever opens it first the administrator. On a public URL that is a race you can lose, so the start command closes it: it boots the server on the loopback address only, creates the `admin` user, stops it and then starts the real server on all interfaces. On a redeploy the admin already exists and the step does nothing. The address in `APP_URL` is your Railway domain, which is the domain every passkey is bound to, so add a custom domain only before you register passkeys.

### Agent contract

- Public URL: `POCKET_ID_PUBLIC_URL` (`https://` plus the service's `RAILWAY_PUBLIC_DOMAIN`). The OIDC issuer is this URL, discovery is at `/.well-known/openid-configuration` and the admin UI is at `/`.
- Private URL: `http://pocket-id.railway.internal:8080` (`POCKET_ID_PRIVATE_URL`). Use the public URL as the issuer in your app, since that is the issuer Pocket ID signs.
- Credentials: `STATIC_API_KEY` (full admin API access) and `ENCRYPTION_KEY` (do not share, do not change after first boot).
- Auth: send the header `X-API-KEY: $STATIC_API_KEY` on every `/api/` call. The admin user is `admin`; it has no passkey until you mint a one-time login link (last lines of the script) and open it.
- Health: `GET /healthz` returns 204 without credentials.
- API: `GET /api/users`, `POST /api/users/{id}/one-time-access-token`, `GET` and `POST /api/oidc/clients`, `POST /api/oidc/clients/{id}/secrets`, `DELETE /api/oidc/clients/{id}`, `POST /api/oidc/token`.

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| pocket-id | `ghcr.io/pocket-id/pocket-id:v2.19.2@sha256:3ee23895d6a3adb5dd5de801a4fd31fc31b960e6dfbea9b5200e33cf477695eb` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `STATIC_API_KEY` | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'export TRUST_PROXY=true ANALYTICS_DISABLED=true P="${PORT:-8080}"; HOST=127.0.0.1 /app/docker/entrypoint.sh /app/pocket-id & S=$!; i=0; while [ $i -lt 90 ] && ! wget -q -O /dev/null "http://127.0.0.1:$P/healthz"; do i=$((i+1)); sleep 1; done; if wget -q -O /dev/null --header="Content-Type: application/json" --post-data="{\"username\":\"admin\",\"firstName\":\"Admin\",\"lastName\":\"User\",\"email\":\"admin@example.com\"}" "http://127.0.0.1:$P/api/signup/setup"; then echo "[boot] admin user created"; else echo "[boot] admin user already exists"; fi; kill $S; wait $S; echo "[boot] data dir owner=$(stat -c %u:%g /app/data)"; exec /app/docker/entrypoint.sh /app/pocket-id'`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** Authentication

[View on Railway →](https://railway.com/deploy/pocket-id-or-just-updated-oidc-provider-)
