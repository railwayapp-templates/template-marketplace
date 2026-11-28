# Deploy Dagu | (Just Updated) Workflow Engine and Cron Scheduler, YAML DAGs, REST API, Admin Password Generated on Railway

Dagu workflow engine and cron scheduler: YAML DAGs, REST API, admin login

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/dagu-or-just-updated-workflow-engine-and)

## About

**Built for an LLM agent to deploy and use.** There is no `/setup` page and nothing to fill in: the `admin` password and the token-signing secret are generated at deploy time and valid from the first boot. The contract below lists every URL, variable name and the one script that proves it works.

Dagu is an open-source, self-hosted workflow engine and scheduler. You describe a workflow as a DAG in a YAML file (shell commands, scripts, HTTP calls, SSH, sub-DAGs, retries, cron schedules, human approval steps) and Dagu runs it, keeps the logs and run history, and serves a Web UI and a REST API. It is a single binary that stores its state in files, so there is no database or message broker to run.

This template runs one service, the official **Dagu 2.25.7** image (`ghcr.io/dagucloud/dagu`, pinned by digest), with a volume at `/var/lib/dagu`. The volume holds the DAG definitions, the run history and logs, the user store and the queue, so everything survives a redeploy. The start command fixes the ownership of the volume (Railway mounts it as root, Dagu runs as uid 1000), turns on built-in authentication with the generated password and hands over to the stock entrypoint. Dagu listens on the port Railway injects. Allow about a minute for the first deploy to turn healthy.

### Agent contract

- Public URL: `https://` plus the `RAILWAY_PUBLIC_DOMAIN` of the `dagu` service, used below as `DAGU_URL`. It serves the Web UI at `/`, the REST API under `/api/v1` and an MCP endpoint at `/mcp`.
- Private URL: `http://dagu.railway.internal:8080`
- Credentials: user `admin` with the password in `DAGU_ADMIN_PASSWORD`. Tokens are signed with `DAGU_AUTH_TOKEN_SECRET`, which stays the same across redeploys, so sessions survive them.
- Auth: POST `{"username":"admin","password":"..."}` to `/api/v1/auth/login`, then send the returned `token` as `Authorization: Bearer TOKEN` on every other API call. Unauthenticated API calls return 401.
- Health: `GET /health` returns 200 with no credentials

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| dagu | `ghcr.io/dagucloud/dagu:2.25.7@sha256:0b2131f8dfd2775ddf522428f87888a0acba04680263fd078018804c170576a1` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `DAGU_ADMIN_PASSWORD` | (secret) |
| `DAGU_AUTH_TOKEN_SECRET` | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'chown -R 1000:1000 /var/lib/dagu; export DAGU_PORT="${PORT:-8080}" DAGU_AUTH_MODE=builtin DAGU_AUTH_BUILTIN_INITIAL_ADMIN_USERNAME=admin DAGU_AUTH_BUILTIN_INITIAL_ADMIN_PASSWORD="$DAGU_ADMIN_PASSWORD"; exec /usr/local/bin/tini -g -- /entrypoint.sh dagu start-all'`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/dagu`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/dagu-or-just-updated-workflow-engine-and)
