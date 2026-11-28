# Deploy Nod Personal AI Agent with Its Own Computer on Railway

n8n's open-source personal agent with a Linux workspace and browser

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/nod-personal-ai-agent-with-its-own-compu)

## About

Nod is n8n's open-source personal AI agent with its own computer: it researches, fills in forms on real websites, works with files and runs code in a Linux workspace, and asks before it acts. This community template runs the Nod server, its workspace and its browser as Railway services, without Docker.

Upstream self-hosting runs Nod with Docker Compose: the server reaches a workspace container and a browser container through a restricted Docker socket proxy and `docker exec`. Railway services can't run Docker, so this template builds the same images from Nod's pinned source as three services and replaces `docker exec` with a small relay: the server's `docker` command sends each command over the private network to the workspace or browser service, which runs it as the user Nod asks for. The relay allows only the users, folders and commands upstream's own proxy allows, and needs a shared token. Nod's server asks for its access token before anything else.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Nod | [baranberkay96/nod-railway](https://github.com/baranberkay96/nod-railway) (branch: main) (root: /services/server) | Web service |
| browser | [baranberkay96/nod-railway](https://github.com/baranberkay96/nod-railway) (branch: main) (root: /services/browser) | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17.11@sha256:5e806d28c18198f933d25e79989470a47a938f465bf0634e030b416961b3463e` | Database |
| workspace | [baranberkay96/nod-railway](https://github.com/baranberkay96/nod-railway) (branch: main) (root: /services/workspace) | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Nod | 4310 | Port of Nod's web app and API (public domain target). |
| `DATABASE_URL` | Nod | - | Postgres in this project. |
| `NOD_VAULT_KEY` | Nod | - | Encrypts saved model keys and connections (32 bytes, base64). Generated; back it up and never change it. |
| `NOD_AUTH_TOKEN` | Nod | (secret) | Access token you enter to open Nod (full access to your assistant). Generated; 43+ chars of A-Z a-z 0-9 _ -. |
| `NOD_PUBLIC_URL` | Nod | - | Exact HTTPS origin people open; Nod refuses other hosts. Change it when you add a custom domain. |
| `NOD_RELAY_TOKEN` | Nod | (secret) | Shared secret between Nod and its workspace and browser services. Generated. |
| `NOD_BROWSER_RELAY` | Nod | - | Browser service relay on the private network. |
| `NOD_WORKSPACE_RELAY` | Nod | - | Workspace service relay on the private network. |
| `NOD_ANALYTICS_ENABLED` | Nod | false | Anonymous product analytics to n8n (true/false). Off by default here. |
| `NOD_RELAY_PORT` | browser | 7070 | Private relay port Nod connects to. |
| `NOD_RELAY_TOKEN` | browser | (secret) | Must equal the Nod service's relay token (referenced; edit it there). |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres (Nod's threads, memory, schedules, connections). |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `NOD_RELAY_PORT` | workspace | 7070 | Private relay port Nod connects to. |
| `NOD_RELAY_TOKEN` | workspace | (secret) | Must equal the Nod service's relay token (referenced; edit it there). |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/nod`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`
- **Volume:** `/workspace`

**Category:** AI/ML · **Tags:** nod, n8n, ai-agent, personal-assistant, browser-automation · **Languages:** JavaScript, Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/nod-personal-ai-agent-with-its-own-compu)
