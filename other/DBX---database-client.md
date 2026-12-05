# Deploy DBX on Railway

Web database client for Postgres, MySQL, Redis, MongoDB and 100+ more

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/database-client)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/database-client?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=database-client)

[DBX](https://github.com/t8y2/dbx) is a lightweight open-source database client for more than 100 databases: PostgreSQL, MySQL, MariaDB, SQLite, Redis, MongoDB, ClickHouse, SQL Server, Oracle, Elasticsearch, DuckDB, CockroachDB and many more. It has a SQL editor with autocomplete, an editable data grid, schema and ER diagrams, import and export, data transfer between databases, scheduled backups, an AI SQL assistant and a built-in MCP server. This template runs the official DBX Web image (0.6.71) on Railway as one small service, locked with a generated password and with its data kept on a volume.

This is a community template, not made or supported by the DBX authors.

Open your Railway domain and log in with the password in the service's `DBX_PASSWORD` variable (Railway generates it at deploy). Then add a connection.

**Connect to a Railway database:** deploy DBX in the same project as the database and use its private host, for example `postgres.railway.internal` on port `5432`, with the user, password and database name from the database service's variables. Private traffic never leaves Railway and needs no public TCP proxy. For a database in another project, or outside Railway, use its public host and port.

**The password:** `DBX_PASSWORD` is applied on every boot, so change it in the variable and redeploy. If you delete the variable, DBX asks the first visitor to set a password, so keep it set while the domain is public. After a wrong password the login asks for a captcha, and repeated failures lock it for a while.

**Your data:** saved connections (passwords encrypted with a key kept on the volume), query history, snippets, installed drivers and plugins, and scheduled backups all live on the volume at `/app/data`, so they survive redeploys.

**MCP for AI agents:** set `DBX_WEB_MCP_TOKEN` to a long random string and redeploy. DBX then serves Streamable HTTP MCP at `https://your-domain/mcp`; clients send `Authorization: Bearer` with that token. Agents can list connections, read schemas and run queries under the policy in Settings > MCP (read-only, or with writes). `DBX_WEB_MCP_ALLOWED_HOSTS` defaults to the Railway domain; add your custom domain there if you use one.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| dbx | [two-workspaces/dbx](https://github.com/two-workspaces/dbx) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 4224 | Port DBX Web listens on. Do not change. |
| `DBX_PASSWORD` | (secret) | Login password for the web UI, generated for you. It is applied on every boot, so change it here and redeploy. |
| `DBX_WEB_MCP_TOKEN` | (secret) | Optional. A long random bearer token turns on DBX's MCP server at /mcp, so AI agents can query your databases. Empty keeps it off (it can also be turned on in Settings > MCP). |
| `DBX_WEB_COOKIE_SECURE` | 1 | Marks the login cookie Secure, since Railway serves the domain over HTTPS. Keep 1. |
| `DBX_WEB_MCP_ALLOWED_HOSTS` | - | Optional. Host names MCP clients may use, comma-separated. Defaults to the Railway domain. |

## Configuration

- **Healthcheck:** `/api/auth/check`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** Other · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/database-client)
