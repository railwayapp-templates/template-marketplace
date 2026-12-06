# Deploy [UPDATED] n8n v3 + PostgreSQL pgvector (MCP & AI Agent Ready) on Railway

[Dec '26] n8n 3.x workflow automation with pgvector & MCP tools

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/vFXgsT)

## About

Most automation platforms punish you for growing, charging steep monthly fees as soon as you add more steps, AI agents, or workflows. Hosting **n8n 3.x** on Railway gives you the exact same drag-and-drop visual workflow builder and AI assistant tools on your own private cloud workspace. Everything is pre-connected and ready to use the moment you click deploy, so you can focus on building automations instead of managing technology.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `pgvector/pgvector:pg17` | Database |
| n8n | `n8nio/n8n:3.4.4-a527b5e` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | - | Name of the initial database created when the PostgreSQL container initializes. |
| `DATABASE_URL` | Postgres | - | Private internal PostgreSQL connection string for services inside Railway. |
| `POSTGRES_USER` | Postgres | (secret) | Username for the primary PostgreSQL database administrator role. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Auto-generated secret password for authenticating with PostgreSQL. |
| `PORT` | n8n | 5678 | Internal HTTP port that n8n listens on for web and webhook traffic. |
| `WEBHOOK_URL` | n8n | - | Public HTTPS base URL used for generating webhook and OAuth callback links. |
| `DATABASE_URL` | n8n | - | Private PostgreSQL connection string used by n8n to store workflows and logs. |
| `N8N_PROXY_HOPS` | n8n | 1 | Number of reverse proxies in front of n8n for accurate client IP detection. |
| `N8N_ENCRYPTION_KEY` | n8n | - | Auto-generated 32-character secret key used to encrypt saved credentials. |
| `N8N_RUNNERS_ENABLED` | n8n | true | Enables isolated task runners for improved code execution stability. |
| `N8N_BLOCK_ENV_ACCESS_IN_NODE` | n8n | false | Controls whether Code nodes can access environment variables (false allows access). |
| `N8N_DEFAULT_BINARY_DATA_MODE` | n8n | filesystem | Stores binary files on the persistent filesystem volume instead of memory. |
| `N8N_UNVERIFIED_PACKAGES_ENABLED` | n8n | true | Allows installing community and custom MCP nodes from the n8n Settings UI. |
| `N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS` | n8n | true | Enforces strict owner-only file permissions on the n8n configuration file. |
| `N8N_COMMUNITY_PACKAGES_ALLOW_TOOL_USAGE` | n8n | true | Enables community and MCP nodes to be used as tools inside AI Agents. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/node/.n8n`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/vFXgsT)
