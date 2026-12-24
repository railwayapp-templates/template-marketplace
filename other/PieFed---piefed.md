# Deploy PieFed on Railway

Federated discussion forum with PostgreSQL, Redis and persistent storage

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/piefed)

## About

PieFed is an open-source discussion platform for communities, with threaded conversations, voting, topics and moderation tools. It speaks ActivityPub, so members can follow and join communities on Lemmy, Mbin and other PieFed sites. This template runs PieFed 1.9.8 with PostgreSQL, Redis and persistent storage.

PieFed needs a web server, background workers, a scheduler, a database and a cache. This template deploys them as three services: PieFed, PostgreSQL and Redis. Each has its own volume, and only PieFed has a public address. Database, Redis and signing secrets are generated for every install.

The site stays closed to visitors until you finish setup, so nobody can reach it while the administrator account is being created. It runs as a single instance and suits small communities that can accept brief downtime during updates. You pay Railway for the compute, storage and network traffic you use. You are responsible for moderation, backups and updates.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| postgres | `postgres:17-alpine@sha256:84962f84a57fd2e6333de040999ad81cb6497e10bbf428579955fec06c5db325` | Database |
| redis | `redis:7.2-alpine@sha256:2f66de68111e64c3927859f158f8e666066dae2b97d9f82770a6f37a5aa1c335` | Database |
| piefed | [francescoiacono/selfhost-templates](https://github.com/francescoiacono/selfhost-templates) (root: /templates/piefed/platforms/railway) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | postgres | piefed | Database name. Keep piefed. |
| `POSTGRES_USER` | postgres | (secret) | Database user. Keep piefed. |
| `POSTGRES_PASSWORD` | postgres | (secret) | Database password, generated for you. |
| `REDIS_PASSWORD` | redis | (secret) | Redis password, generated for you. |
| `PORT` | piefed | 8080 | Internal web port. Keep 8080. |
| `REDIS_HOST` | piefed | - | Private Redis address. Filled in automatically. |
| `SECRET_KEY` | piefed | (secret) | Signing secret, generated for you. Never change it after setup. |
| `REDIS_PASSWORD` | piefed | (secret) | Redis password. Filled in automatically. |
| `GUNICORN_WORKERS` | piefed | 2 | Web worker processes. More workers use more memory. |
| `CELERY_CONCURRENCY` | piefed | 2 | Background jobs run at once. Higher values use more memory. |
| `INITIAL_ADMIN_NAME` | piefed | - | Admin username: 3-30 lowercase letters, digits or underscores, starting with a letter. Delete after setup. |
| `INITIAL_ADMIN_EMAIL` | piefed | - | Email address for the first administrator. Delete after setup. |
| `INITIAL_ADMIN_PASSWORD` | piefed | (secret) | Generated admin password. Save it in a password manager, then delete this variable after setup. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `sh -ec 'test -n "$REDIS_PASSWORD"; echo "requirepass $REDIS_PASSWORD" | docker-entrypoint.sh redis-server - --appendonly yes'`
- **Volume:** `/data`
- **Healthcheck:** `/readyz`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other · **Languages:** Python, JavaScript, Shell, TypeScript, Dockerfile

[View on Railway →](https://railway.com/deploy/piefed)
