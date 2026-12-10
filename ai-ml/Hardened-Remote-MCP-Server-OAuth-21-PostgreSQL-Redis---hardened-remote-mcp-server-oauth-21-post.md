# Deploy Hardened Remote MCP Server (OAuth 2.1 + PostgreSQL + Redis) on Railway

Stateless MCP Streamable HTTP server with OAuth 2.1, Postgres & Redis.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/hardened-remote-mcp-server-oauth-21-post)

## About

Hardened Remote MCP Server (OAuth 2.1 + PostgreSQL + Redis) is a production-ready 3-service Model Context Protocol starter built with Node.js 22, TypeScript, `@modelcontextprotocol/sdk` Streamable HTTP, Express 5, PostgreSQL 18, and Redis 8. It deploys in one click with zero required inputs, auto-generated admin password, RFC 9728/8414/7591/8707 OAuth 2.1 + PKCE, Redis Lua rate limiting, and persistent multi-tenant audit logging.

Hosting Hardened Remote MCP Server (OAuth 2.1 + PostgreSQL + Redis) on Railway provisions a complete remote AI tool backend over Railway private networking: a stateless Streamable HTTP MCP server (`mcp-server`) that scales across replicas without sticky sessions, managed PostgreSQL 18 storing dynamically registered OAuth clients, SHA-256 hashed tokens, client-scoped notes, and tool audit logs (`mcp_audit_logs`), and managed Redis 8 enforcing atomic Lua rate limits and instant token revocation across replicas. Every deployment derives its HTTPS OAuth issuer automatically from `RAILWAY_PUBLIC_DOMAIN` and generates a 24-character `MCP_ADMIN_PASSWORD`, so you can connect Claude, ChatGPT, Cursor, or MCP Inspector in under 60 seconds.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| mcp-server | [aymenkani/mcp-oauth-railway-starter](https://github.com/aymenkani/mcp-oauth-railway-starter) | Web service |
| Redis | `redis:8.2` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | mcp-server | 8080 | HTTP port that the Express 5 Streamable HTTP MCP server listens on for Railway public domain routing. |
| `REDIS_URL` | mcp-server | - | Redis connection string wired over Railway private networking powering atomic Lua rate limits, OAuth consent flow state, and instant token revocation. |
| `DATABASE_URL` | mcp-server | - | PostgreSQL connection string wired over Railway private networking storing OAuth clients, hashed tokens, client-scoped notes, and tool audit logs. |
| `MCP_SERVER_NAME` | mcp-server | hardened-mcp-server | Display name advertised in OAuth 2.1 Protected Resource Metadata and MCP server capabilities. |
| `MCP_ADMIN_PASSWORD` | mcp-server | (secret) | Auto-generated 24-character operator password (minimum 12 characters) used on the OAuth 2.1 consent page to approve AI clients. |
| `MCP_RATE_LIMIT_PER_MIN` | mcp-server | 60 | Maximum authenticated MCP requests allowed per minute per OAuth client (5–1000), enforced across all replicas via Redis Lua. |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML · **Languages:** TypeScript, JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/hardened-remote-mcp-server-oauth-21-post)
