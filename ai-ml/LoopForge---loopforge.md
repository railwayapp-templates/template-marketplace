# Deploy LoopForge on Railway

Self-hosted agent workspace with chat, workflows, and MySQL.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/loopforge)

## About

LoopForge is a self-hosted team workspace for delivering software with coding agents. Its browser-based Main Bot coordinates repositories, project roles, workflows, approvals, and execution evidence in one place. This deployment packages the web UI and API in a pinned GHCR image and stores durable application state in MySQL with Railway-managed volumes.

Railway runs the pinned LoopForge container alongside MySQL, provides an HTTPS service domain, and persists application and database data with volumes. The app is configured for Railway's private MySQL network and public web routing on port 8080.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MySQL | `mysql:8.4.13` | Database |
| loopforge | `ghcr.io/tencent/loopforge:0.3.8` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `MYSQLPORT` | MySQL | 3306 |
| `MYSQLUSER` | MySQL | root |
| `MYSQLPASSWORD` | MySQL | (secret) |
| `MYSQL_ROOT_PASSWORD` | MySQL | (secret) |
| `HOME` | loopforge | /data/home |
| `PORT` | loopforge | 8080 |
| `AGENTFLOW_HTTP_PORT` | loopforge | 8080 |
| `AGENTFLOW_ALLOW_SIGNUP` | loopforge | true |
| `AGENTFLOW_AUTH_REQUIRED` | loopforge | true |
| `AGENTFLOW_SECURE_COOKIES` | loopforge | true |
| `AGENTFLOW_SESSION_SECRET` | loopforge | (secret) |
| `AGENTFLOW_RUNTIME_CLI_DIR` | loopforge | /data/cli |
| `AGENTFLOW_CONVERSATION_DIR` | loopforge | /data/conversations |
| `AGENTFLOW_CLARIFY_SESSION_DIR` | loopforge | /data/clarify |
| `AGENTFLOW_ASSISTANT_SESSION_DIR` | loopforge | /data/assistant |

## Configuration

- **Start command:** `docker-entrypoint.sh mysqld --innodb-use-native-aio=0 --disable-log-bin --performance_schema=0 --innodb-buffer-pool-size=1G`
- **Volume:** `/var/lib/mysql`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/loopforge)
