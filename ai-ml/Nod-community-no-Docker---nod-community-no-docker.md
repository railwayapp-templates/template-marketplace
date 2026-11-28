# Deploy Nod (community, no Docker) on Railway

Community template for n8n's Nod agent, no Docker host. Not by n8n.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/nod-community-no-docker)

## About

[Nod](https://github.com/n8n-io/nod) is n8n's open source personal agent with its own Linux workspace and browser. It chases invoices, preps your calls and works on real websites, and asks before it acts for you. This **community** template runs it as ordinary Railway services. It is not made or supported by n8n.

Nod's own self-host setup needs a machine with Docker, because the server starts and controls its workspace and browser containers. This template uses a remote runtime from the [`remote-runtime`](https://github.com/samiabid/nod/tree/remote-runtime) branch of a fork instead: the workspace and browser each run a small relay, and the server reaches them over Railway's private network with a shared token. Four services deploy together: server, workspace, browser and Postgres, each with its own volume. The access token, Vault key and relay token are generated fresh for every deploy. The change is proposed upstream in [n8n-io/nod discussion #833](https://github.com/n8n-io/nod/discussions/833).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| browser | [samiabid/nod](https://github.com/samiabid/nod) | Database |
| workspace | [samiabid/nod](https://github.com/samiabid/nod) | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| server | [samiabid/nod](https://github.com/samiabid/nod) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `NOD_RELAY_ROLE` | browser | browser | Which relay this service runs. Leave as browser. |
| `NOD_RELAY_TOKEN` | browser | (secret) | Shared secret the server uses to reach this relay. Leave as is. |
| `NOD_RELAY_PREPARE` | browser | /data | Volume path handed to the browser user. Leave as /data. |
| `NOD_RELAY_ROLE` | workspace | workspace | Which relay this service runs. Leave as workspace. |
| `NOD_RELAY_TOKEN` | workspace | (secret) | Shared secret the server uses to reach this relay. Leave as is. |
| `NOD_RELAY_PREPARE` | workspace | /workspace | Volume path handed to the workspace user. Leave as /workspace. |
| `POSTGRES_DB` | Postgres | railway | Name of the database created on first start. |
| `DATABASE_URL` | Postgres | - | Private connection string for this database. |
| `POSTGRES_USER` | Postgres | (secret) | Superuser created on first start. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Superuser password, generated fresh for every deploy. |
| `PORT` | server | 4310 | Port Nod listens on. The public domain points here. |
| `NOD_RUNTIME` | server | remote | Runs the workspace and browser as separate services. Leave as remote. |
| `DATABASE_URL` | server | - | Database connection, taken from the Postgres service. |
| `NOD_VAULT_KEY` | server | - | Encrypts saved logins. Generated per deploy. Back it up. |
| `NOD_AUTH_TOKEN` | server | (secret) | Paste this into Nod to sign in. Generated per deploy. |
| `NOD_PUBLIC_URL` | server | - | Address you open Nod at, from the public domain. |
| `NOD_REMOTE_TOKEN` | server | (secret) | Shared secret for the workspace and browser relays. Generated per deploy. |
| `NOD_REMOTE_BROWSER` | server | - | Private address of the browser relay. |
| `NOD_REMOTE_WORKSPACE` | server | - | Private address of the workspace relay. |

## Configuration

- **Start command:** `node /opt/nod-relay/relay.mjs -- node /app/worker.mjs`
- **Volume:** `/data`
- **Start command:** `node /opt/nod-relay/relay.mjs`
- **Volume:** `/workspace`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `sh -c 'mkdir -p /var/lib/nod/workspaces && chown node:node /var/lib/nod /var/lib/nod/workspaces && exec env HOME=/home/node setpriv --reuid=1000 --regid=1000 --init-groups node --import tsx src/server/index.ts'`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/nod`

**Category:** AI/ML · **Languages:** TypeScript, JavaScript, CSS, Shell, Python, HTML, PowerShell, NSIS, Dockerfile, Go

[View on Railway →](https://railway.com/deploy/nod-community-no-docker)
