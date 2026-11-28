# Deploy Taiga | (Just Updated) Jira Alternative, Agile Kanban and Scrum, Sign-up Closed on Railway

Taiga agile project management, Kanban and Scrum, Jira alternative

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/taiga-or-just-updated-jira-alternative-a)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the admin login, the signing key, the broker credentials and the database password are generated, the admin user is created before the API is reachable, public registration is closed, and the API refuses every write without a token. Taiga is an open-source agile project management platform with Kanban boards, Scrum sprints, epics, user stories, issues and a wiki, the self-hosted alternative to Jira, Trello and Linear.

This template runs five services: **app**, Taiga 6.10.2 (the API, the background worker with its scheduler, the protected-media service and the web client behind nginx), public on port 8080 with a healthcheck at `/healthz` and a volume at `/taiga-back/media` for attachments and avatars; **events**, the Taiga live-update websocket relay (taiga-events 6.10.0); **db**, PostgreSQL 16 with a volume at `/var/lib/postgresql`; and **asyncmq** and **eventsmq**, two RabbitMQ 4 brokers for background jobs and live updates, each with a volume at `/var/lib/rabbitmq`. The app, db and broker services run from thin wrapper images over the pinned upstream images, pinned by tag and digest; events is upstream's own image.

**What the wrapper fixes.** Upstream's compose stack runs the API, the worker, the web client, the protected-media service and an nginx gateway as separate containers that share one media directory. Railway allows one volume per service, so the wrapper runs them in the one `app` service: nginx listens on Railway's port, serves the web client and static files and sends the API, the media and the websocket route to the right process. Every address in the web client is derived from the service's own public domain, the first install creates the database schema and the admin user, and the volume is handed to the right owner before the processes start. RabbitMQ 4 refuses the transient queues the worker declares until a deprecated-feature switch is permitted, and the broker image sets it, with the memory alarm sized from the container's limit. Redeploys keep the secrets, the database and the attachments.

**Using it.** Open the `app` domain and sign in with `DJANGO_SUPERUSER_USERNAME` and `DJANGO_SUPERUSER_PASSWORD` from the `app` service. An agent posts the same two values to `/api/v1/auth` and sends the returned `auth_token` as a bearer token to the API. Email sending is off (messages go to the `app` log); set the SMTP variables on the `app` service to invite people by email. The first boot runs the database migration and takes a few minutes; the gateway answers `/healthz` while it runs.

**License.** Taiga's back end, events and protected-media service are under the MPL-2.0 and its web client under the AGPL-3.0; the wrapper images only package them.

### Agent contract

- Public URL: `https://` plus the `RAILWAY_PUBLIC_DOMAIN` variable of the `app` service (web client and API)
- Private URL: `http://app.railway.internal:8080`
- Credentials: the variables `DJANGO_SUPERUSER_USERNAME` and `DJANGO_SUPERUSER_PASSWORD` on the `app` service
- Auth: request a token with `POST /api/v1/auth` (JSON body `type` normal, `username`, `password`) and send `Authorization: Bearer` plus the returned `auth_token`; every write to `/api/v1` answers 401 without it
- Health: `GET /healthz` returns 200 without credentials (the gateway answers it while the first migration runs); `GET /api/v1/` returns 200 once the API is running

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| events | `taigaio/taiga-events:6.10.0@sha256:92fc0822564f891700d74d23fa44951adf2845cf50c9e56bfd0ef29abdc1ab40` | Worker |
| eventsmq | `ghcr.io/bon5co/taiga-railway-rabbitmq:6.10.2@sha256:5dd64095ee037433810daf1451fd0479b64ce2b2a17352ba72f0655c40a2c059` | Database |
| asyncmq | `ghcr.io/bon5co/taiga-railway-rabbitmq:6.10.2@sha256:5dd64095ee037433810daf1451fd0479b64ce2b2a17352ba72f0655c40a2c059` | Database |
| db | `ghcr.io/bon5co/taiga-railway-db:6.10.2@sha256:e414642b16b2adf979b6be9b92b97663651882a197868f8eacf5358aa890a40f` | Database |
| app | `ghcr.io/bon5co/taiga-railway-app:6.10.2@sha256:aacd7aa518559bfb2ab64bfe108d2d3bd349e33791ff14f06d05bdb8dfda0a46` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `RABBITMQ_USER` | events | (secret) |
| `TAIGA_SECRET_KEY` | events | (secret) |
| `RABBITMQ_DEFAULT_USER` | eventsmq | (secret) |
| `RABBITMQ_DEFAULT_USER` | asyncmq | (secret) |
| `POSTGRES_PASSWORD` | db | (secret) |
| `TAIGA_SECRET_KEY` | app | (secret) |
| `POSTGRES_PASSWORD` | app | (secret) |
| `DJANGO_SUPERUSER_PASSWORD` | app | (secret) |
| `DJANGO_SUPERUSER_USERNAME` | app | (secret) |

## Configuration

- **Volume:** `/var/lib/rabbitmq`
- **Volume:** `/var/lib/postgresql`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/taiga-back/media`

**Category:** Other

[View on Railway →](https://railway.com/deploy/taiga-or-just-updated-jira-alternative-a)
