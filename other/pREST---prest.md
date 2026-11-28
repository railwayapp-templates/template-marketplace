# Deploy pREST on Railway

Instant REST and MCP API for Postgres, with JWT auth enforced

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/prest)

## About

[pREST](https://github.com/prest/prest) (prestd) serves an instant REST API and an MCP endpoint on top of PostgreSQL: CRUD on every table, filtering, joins, custom SQL routes and a built-in Studio UI, without writing a backend.

This template runs pREST against a private Railway Postgres database with authentication forced on.

- pREST service (prest/prest:v2) on port 3000 with a public domain
- Postgres service with a persistent volume, reachable only over the private network by pREST
- Generated secrets: PREST_JWT_KEY (token signing key) and PREST_ADMIN_PASSWORD (admin login)
- JWT auth enforced: every table, catalog, query and /_mcp request without a valid token gets 401; only /auth, /_health, /_ready and the static Studio assets are open
- A readable pre-deploy step creates the auth table and seeds the admin user (bcrypt hash) on first deploy

**After deploy:**

1. Open the pREST service Variables tab and copy PREST_ADMIN_PASSWORD (username: PREST_ADMIN_USER, default admin).
2. Get a token: POST https://YOUR-RAILWAY-DOMAIN/auth with JSON body {"username":"admin","password":"..."}. Tokens are valid for 6 hours.
3. Call the API with the header Authorization: Bearer TOKEN, for example GET https://YOUR-RAILWAY-DOMAIN/railway/public/your_table (database is railway, schema public).
4. Create your tables with the Postgres service Data tab or any SQL client; pREST picks them up immediately.
5. Point MCP clients at https://YOUR-RAILWAY-DOMAIN/_mcp with the same bearer token. Studio is at https://YOUR-RAILWAY-DOMAIN/_studio.
6. Changing PREST_ADMIN_PASSWORD later does not rotate the existing user; the seed runs only once. Update the password column of public.prest_users with a bcrypt hash instead.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| pREST | `prest/prest:v2` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | pREST | 3000 | Port pREST listens on; the public domain targets it. |
| `PREST_DEBUG` | pREST | false | Debug mode. Keep false in production. |
| `DATABASE_URL` | pREST | - | Postgres connection string pREST serves (private network). |
| `PREST_JWT_KEY` | pREST | - | HS256 signing key for login tokens. Must be at least 32 characters or pREST silently disables auth. |
| `PREST_JWT_ALGO` | pREST | HS256 | JWT signing algorithm used with PREST_JWT_KEY. |
| `PREST_SEED_SQL` | pREST | - | Readable first-deploy seed run by the pre-deploy command: creates pREST's auth table and the admin user with a bcrypt password (runs once). |
| `PREST_SSL_MODE` | pREST | disable | Postgres SSL mode; private network traffic does not need SSL. |
| `PREST_LOG_LEVEL` | pREST | INFO | Log level (DEBUG, INFO, WARN, ERROR). |
| `PREST_ADMIN_USER` | pREST | (secret) | Username of the admin user seeded on first deploy. |
| `PREST_AUTH_ENABLED` | pREST | true | Forces JWT auth on every table, catalog, query and MCP route. Keep true. |
| `PREST_CACHE_ENABLED` | pREST | false | Response cache for GET requests (off by default). |
| `PREST_ADMIN_PASSWORD` | pREST | (secret) | Generated password of the seeded admin user. Use it at POST /auth. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Start command:** `/bin/prestd`
- **Healthcheck:** `/_health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/prest)
