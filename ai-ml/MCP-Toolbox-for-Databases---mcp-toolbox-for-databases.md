# Deploy MCP Toolbox for Databases on Railway

Remote MCP server with PostgreSQL tools behind a bearer-token gateway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mcp-toolbox-for-databases)

## About

[MCP Toolbox for Databases](https://github.com/googleapis/mcp-toolbox) is Google's open-source MCP server for databases. It gives AI agents and MCP clients ready-made tools to explore schemas, run SQL and inspect database health.

This template runs MCP Toolbox 1.17.0 as a remote MCP endpoint with its 29 prebuilt PostgreSQL tools, connected over TLS to a private Railway PostgreSQL 17 database. A small Caddy gateway is the only public service: every MCP request must carry `Authorization: Bearer YOUR_MCP_AUTH_TOKEN`, a 48-character token generated at deploy time, and anything else gets 401. Toolbox and PostgreSQL stay on Railway's private network.

After deployment, copy the gateway's domain and its `MCP_AUTH_TOKEN` variable, then point your MCP client at `https://YOUR-GATEWAY-DOMAIN/mcp` with that bearer token. To serve your own PostgreSQL database instead, change the Toolbox service's `POSTGRES_*` variables.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17@sha256:5e806d28c18198f933d25e79989470a47a938f465bf0634e030b416961b3463e` | Database |
| MCP Gateway | `caddy:2.11.9-alpine@sha256:003a97808e781aa9f7e75cc2f43d34d461099031faf5e20faefb9f61126836f0` | Web service |
| MCP Toolbox | `us-central1-docker.pkg.dev/database-toolbox/toolbox/toolbox:1.17.0@sha256:7b3274f99391e60e6ece5cab407712e6c8101153114449f4112f04c44704c103` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Database created on first boot. |
| `DATABASE_URL` | Postgres | - | Private connection URL for other services. |
| `POSTGRES_USER` | Postgres | (secret) | PostgreSQL superuser name. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated PostgreSQL password (letters and digits). |
| `PORT` | MCP Gateway | 8080 | Public gateway port. |
| `MCP_AUTH_TOKEN` | MCP Gateway | (secret) | Generated bearer token. MCP clients send Authorization: Bearer <token>. |
| `TOOLBOX_UPSTREAM` | MCP Gateway | - | Private MCP Toolbox endpoint. |
| `PORT` | MCP Toolbox | 5000 | Private MCP Toolbox port. |
| `POSTGRES_HOST` | MCP Toolbox | - | Database host. Point it at another PostgreSQL to serve that database. |
| `POSTGRES_PORT` | MCP Toolbox | 5432 | Database port. |
| `POSTGRES_USER` | MCP Toolbox | (secret) | Database user. Use a least-privilege role for production data. |
| `POSTGRES_DATABASE` | MCP Toolbox | - | Database name. |
| `POSTGRES_PASSWORD` | MCP Toolbox | (secret) | Database password. Use letters, digits, - _ . only (Toolbox substitutes it into YAML). |
| `POSTGRES_QUERY_PARAMS` | MCP Toolbox | {sslmode: require} | Connection parameters as a YAML mapping. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -ec 'case "${MCP_AUTH_TOKEN:-}" in "" | *[!A-Za-z0-9]*) echo "MCP_AUTH_TOKEN must be letters and digits only" >&2; exit 64;; esac; [ "${#MCP_AUTH_TOKEN}" -ge 32 ] || { echo "MCP_AUTH_TOKEN must be at least 32 characters" >&2; exit 64; }; [ -n "${TOOLBOX_UPSTREAM:-}" ] && [ -n "${PORT:-}" ] || { echo "TOOLBOX_UPSTREAM and PORT are required" >&2; exit 64; }; printf %s "ewoJYWRtaW4gb2ZmCglhdXRvX2h0dHBzIG9mZgoJcGVyc2lzdF9jb25maWcgb2ZmCn0KCjp7JFBPUlR9IHsKCUBoZWFsdGggewoJCXBhdGggL2hlYWx0aHoKCQltZXRob2QgR0VUIEhFQUQKCX0KCWhhbmRsZSBAaGVhbHRoIHsKCQlyZXF1ZXN0X2hlYWRlciAtQXV0aG9yaXphdGlvbgoJCXJld3JpdGUgKiAvaGVhbHRoegoJCXJldmVyc2VfcHJveHkgeyRUT09MQk9YX1VQU1RSRUFNfQoJfQoKCUBhdXRob3JpemVkIGhlYWRlciBBdXRob3JpemF0aW9uICJCZWFyZXIgeyRNQ1BfQVVUSF9UT0tFTn0iCgloYW5kbGUgQGF1dGhvcml6ZWQgewoJCXJldmVyc2VfcHJveHkgeyRUT09MQk9YX1VQU1RSRUFNfSB7CgkJCWhlYWRlcl91cCAtQXV0aG9yaXphdGlvbgoJCQloZWFkZXJfdXAgWC1Gb3J3YXJkZWQtUHJvdG8ge2h0dHAucmVxdWVzdC5oZWFkZXIuWC1Gb3J3YXJkZWQtUHJvdG99CgkJfQoJfQoKCWhhbmRsZSB7CgkJaGVhZGVyIFdXVy1BdXRoZW50aWNhdGUgIkJlYXJlciByZWFsbT1cIm1jcC10b29sYm94XCIiCgkJcmVzcG9uZCAiVW5hdXRob3JpemVkIiA0MDEKCX0KfQo=" | base64 -d >/tmp/Caddyfile; exec caddy run --config /tmp/Caddyfile --adapter caddyfile'`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/toolbox --prebuilt postgres --address :: --port 5000`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/mcp-toolbox-for-databases)
