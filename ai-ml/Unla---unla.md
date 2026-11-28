# Deploy Unla on Railway

MCP gateway that turns REST APIs and MCP servers into one endpoint

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/unla)

## About

[Unla](https://github.com/AmoyLab/Unla) is a lightweight MCP gateway written in Go. It turns existing REST APIs and MCP servers into MCP servers through configuration alone, with no code changes, and ships a web admin UI for managing tenants, users, MCP server configs, OpenAPI imports and config versions.

This template runs the official all-in-one Unla image as a single service:

- **Unla** (ghcr.io/amoylab/unla/allinone): nginx on port 80 serves the admin UI and proxies `/api` to the API server and `/gateway` to the MCP gateway. A bundled mock backend runs internally only.
- **Volume** at `/app/data` holding the SQLite database (users, tenants, MCP server configs and their version history).
- **Generated secrets:** the super admin password and the JWT signing key are generated per deployment.
- **Auth:** the admin UI and the whole `/api` management API require login. No default password is shipped.

**After deploy:**

1. Open the service's **Variables** tab and copy `SUPER_ADMIN_PASSWORD`.
2. Open `https://YOUR-RAILWAY-DOMAIN` and log in as `admin` with that password.
3. Change the password in the UI if you like. The variable only seeds the account on first boot, so later edits to it have no effect.
4. Add MCP servers or import an OpenAPI spec. Gateway endpoints are served at `https://YOUR-RAILWAY-DOMAIN/gateway/...`.
5. Optional: to enable Google or GitHub login, create an OAuth app with the redirect URI shown in `GOOGLE_OAUTH_REDIRECT_URI` / `GITHUB_OAUTH_REDIRECT_URI` and add `GOOGLE_OAUTH_CLIENT_ID` + `GOOGLE_OAUTH_CLIENT_SECRET` (or the `GITHUB_` equivalents) as variables.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Unla | `ghcr.io/amoylab/unla/allinone:v0.10.0` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Container timezone. |
| `ENV` | production | Runtime environment name. |
| `PORT` | 5234 | Port the Unla API server listens on internally; nginx on port 80 proxies /api to it. Keep 5234. |
| `GIN_MODE` | release | Gin web framework mode; release disables debug logging. |
| `LOGGER_LEVEL` | info | Log level of the MCP gateway (debug, info, warn, error). |
| `OAUTH2_ISSUER` | - | Issuer URL of the gateway's built-in OAuth2 server. |
| `GATEWAY_DB_NAME` | /app/data/unla.db | SQLite database file for the gateway, same file as the API server. |
| `GATEWAY_DB_TYPE` | sqlite | Database type for the gateway config storage. |
| `APISERVER_DB_NAME` | /app/data/unla.db | SQLite database file for the API server, on the persistent volume. |
| `APISERVER_DB_TYPE` | sqlite | Database type for the API server (sqlite on the attached volume). |
| `GATEWAY_STORAGE_TYPE` | db | Where the gateway reads MCP server configs from (db = shared database). |
| `SUPER_ADMIN_PASSWORD` | (secret) | Generated password of the initial super admin account (only applied on first boot; change it later in the UI). |
| `SUPER_ADMIN_USERNAME` | (secret) | Username of the initial super admin account, created on first boot. |
| `APISERVER_JWT_DURATION` | 24h | How long an admin UI login token stays valid. |
| `APISERVER_LOGGER_FORMAT` | json | Log format of the API server (json or console). |
| `APISERVER_JWT_SECRET_KEY` | (secret) | Generated secret used to sign admin UI login tokens (JWT). |
| `GITHUB_OAUTH_REDIRECT_URI` | - | Redirect URI for optional GitHub login. |
| `GOOGLE_OAUTH_REDIRECT_URI` | - | Redirect URI for optional Google login. |
| `VITE_GATEWAY_SERVICE_BASE_URL` | - | Public base URL of the MCP gateway shown in the admin UI. |

## Configuration

- **Healthcheck:** `/api/auth/oauth/providers`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** AI/ML · **Tags:** mcp, gateway, ai, api

[View on Railway →](https://railway.com/deploy/unla)
