# Deploy MCPHub MCP Server Hub + Postgres on Railway

Self-hosted MCP server hub with Postgres, admin and bearer key generated

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mcphub-mcp-server-hub-postgres)

## About

MCPHub is an open source hub for Model Context Protocol servers. You add MCP servers once (npx, uvx, or remote HTTP/SSE servers), organize them into groups, and every AI client connects to a single endpoint: `/mcp` for everything, `/mcp/` for a curated set, or `/mcp/$smart` for vector search over all your tools.

This template runs MCPHub 1.2.6 in database mode with PostgreSQL (pgvector), the upstream recommendation for production. It is locked down from the first second: the admin password, the MCP bearer key, the session secret and the credential encryption key are all generated at deploy time, so there is no default login and no open MCP endpoint. Self registration stays off.

**Plan note:** each stdio MCP server runs as its own child process. A few servers fit the Trial plan; plan on Hobby if you run many.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MCPHub | `samanhappy/mcphub:1.2.6` | Web service |
| Postgres | `pgvector/pgvector:pg17` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | MCPHub | 3000 | MCPHub listen port. Railway probes $PORT for the healthcheck, so keep it equal to the port the app binds (MCPHub reads PORT). |
| `DB_URL` | MCPHub | - | Postgres connection string. Setting it switches MCPHub to database mode; tables are created on boot. |
| `NODE_ENV` | MCPHub | production | Keep production. Development mode seeds the well known admin / admin123 login when ADMIN_PASSWORD is empty. |
| `JWT_SECRET` | MCPHub | (secret) | Signs dashboard login tokens. Must stay stable, or every redeploy logs everyone out. |
| `TRUST_PROXY` | MCPHub | 1 | Trust one proxy hop (the Railway edge) so rate limits and logs see the real client IP. |
| `ADMIN_PASSWORD` | MCPHub | (secret) | Password for the bootstrap admin user (username: admin). Only read on the first boot, while no users exist; change it later in the dashboard. |
| `MCP_BEARER_KEY` | MCPHub | - | Bearer key for the MCP endpoints (/mcp, /sse) and the admin API. Seeded once on first boot as the key railway-default and stored hashed; rotate it later under Settings, Keys (changing this variable afterwards has no effect). |
| `OPENAI_API_KEY` | MCPHub | (secret) | Optional. Embeddings for Smart Routing (enable it with SMART_ROUTING_ENABLED=true). Not needed to boot. |
| `INSTALL_BASE_URL` | MCPHub | - | Public URL shown in the dashboard for client connection snippets and used for OAuth callbacks. |
| `MCPHUB_SETTING_PATH` | MCPHub | /app/data/mcp_settings.json | Settings file on the volume. Without it the image entrypoint uses the bundled /app/mcp_settings.json, which imports four demo MCP servers and skips the seeded bearer key. |
| `SMART_ROUTING_ENABLED` | MCPHub | - | Optional. Set to true to enable Smart Routing (vector tool search over pgvector). Needs OPENAI_API_KEY or an OpenAI compatible OPENAI_API_BASE_URL. |
| `MCPHUB_CREDENTIAL_ENCRYPTION_KEY` | MCPHub | (secret) | 32 byte base64 key that encrypts per user MCP server credentials in Postgres. Database mode requires it to save personal credentials. Never change it once credentials exist. |
| `POSTGRES_DB` | Postgres | mcphub | Database name. |
| `DATABASE_URL` | Postgres | - | Private network connection string (includes the port). |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser (MCPHub runs CREATE EXTENSION vector on boot). |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password. |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL via the TCP proxy (for psql, GUI clients and backups). |
| `DATABASE_PRIVATE_URL` | Postgres | - | Private network connection string (same as DATABASE_URL). |

## Configuration

- **Start command:** `sh -c 'echo Ly8gRmlyc3QgYm9vdCBzZWVkIGZvciBNQ1BIdWIgb24gUmFpbHdheS4gUnVucyBiZWZvcmUgdGhlIHN0b2NrIGVudHJ5cG9pbnQuCi8vIFdoZW4gbm8gc2V0dGluZ3MgZmlsZSBleGlzdHMgeWV0LCB3cml0ZXMgb25lIHRoYXQgaG9sZHMgYSBzaW5nbGUgc3lzdGVtIGJlYXJlciBrZXkgdGFrZW4KLy8gZnJvbSBNQ1BfQkVBUkVSX0tFWS4gT24gdGhlIGZpcnN0IGRhdGFiYXNlIG1vZGUgYm9vdCBNQ1BIdWIgaW1wb3J0cyB0aGF0IGtleSBpbnRvIFBvc3RncmVzCi8vIGFuZCByZXdyaXRlcyB0aGUgZmlsZSB3aXRoIHRoZSBTSEEtMjU2IGhhc2ggKG1pZ3JhdGlvbi50cyBzY3J1YlNvdXJjZUZpbGVTZWNyZXRzKSwgc28gdGhlCi8vIHBsYWludGV4dCBuZXZlciBzdGF5cyBvbiBkaXNrLiBMYXRlciBib290cyBmaW5kIHRoZSBmaWxlIGFuZCBsZWF2ZSBldmVyeXRoaW5nIGFsb25lLgovLyBUaGUgYmFzZTY0IG9mIHRoaXMgZmlsZSBpcyBlbWJlZGRlZCBpbiB0aGUgTUNQSHViIHN0YXJ0Q29tbWFuZCBpbiBzZXJpYWxpemVkLWNvbmZpZy5qc29uLgpjb25zdCBmcyA9IHJlcXVpcmUoJ2ZzJyk7CmNvbnN0IGNyeXB0byA9IHJlcXVpcmUoJ2NyeXB0bycpOwpjb25zdCBmaWxlID0gJy9hcHAvZGF0YS9tY3Bfc2V0dGluZ3MuanNvbic7CmNvbnN0IHRva2VuID0gKHByb2Nlc3MuZW52Lk1DUF9CRUFSRVJfS0VZIHx8ICcnKS50cmltKCk7CmlmIChmcy5leGlzdHNTeW5jKGZpbGUpKSB7CiAgY29uc29sZS5sb2coJ1tzZWVkXSBzZXR0aW5ncyBmaWxlIGV4aXN0cywgbGVhdmluZyBpdCB1bnRvdWNoZWQnKTsKfSBlbHNlIGlmICghdG9rZW4pIHsKICBjb25zb2xlLmxvZygnW3NlZWRdIE1DUF9CRUFSRVJfS0VZIGlzIGVtcHR5LCBubyBiZWFyZXIga2V5IHNlZWRlZCcpOwp9IGVsc2UgewogIGZzLm1rZGlyU3luYygnL2FwcC9kYXRhJywgeyByZWN1cnNpdmU6IHRydWUgfSk7CiAgY29uc3Qgc2V0dGluZ3MgPSB7CiAgICBtY3BTZXJ2ZXJzOiB7fSwKICAgIHVzZXJzOiBbXSwKICAgIGJlYXJlcktleXM6IFsKICAgICAgewogICAgICAgIGlkOiBjcnlwdG8ucmFuZG9tVVVJRCgpLAogICAgICAgIG5hbWU6ICdyYWlsd2F5LWRlZmF1bHQnLAogICAgICAgIHRva2VuLAogICAgICAgIGVuYWJsZWQ6IHRydWUsCiAgICAgICAga2luZDogJ3N5c3RlbScsCiAgICAgICAgYWNjZXNzVHlwZTogJ2FsbCcsCiAgICAgICAgYWxsb3dlZEdyb3VwczogW10sCiAgICAgICAgYWxsb3dlZFNlcnZlcnM6IFtdLAogICAgICB9LAogICAgXSwKICB9OwogIGZzLndyaXRlRmlsZVN5bmMoZmlsZSwgSlNPTi5zdHJpbmdpZnkoc2V0dGluZ3MsIG51bGwsIDIpLCB7IG1vZGU6IDBvNjAwIH0pOwogIGNvbnNvbGUubG9nKCdbc2VlZF0gd3JvdGUgZmlyc3QgYm9vdCBzZXR0aW5ncyB3aXRoIG9uZSBiZWFyZXIga2V5IChyYWlsd2F5LWRlZmF1bHQpJyk7Cn0K | base64 -d > /tmp/seed-settings.js && node /tmp/seed-settings.js && unset MCP_BEARER_KEY && exec /usr/local/bin/entrypoint.sh node dist/index.js'`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`
- **Start command:** `docker-entrypoint.sh postgres -c "listen_addresses=*"`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/mcphub-mcp-server-hub-postgres)
