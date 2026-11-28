# Deploy OpenProject on Railway

Self-hosted Jira alternative — tasks, Gantt charts, time tracking & wikis.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openproject-1)

## About

OpenProject is open-source project management: work packages, Gantt charts, boards, time and cost tracking, wikis, and meeting minutes, all in one Rails application backed by Postgres. It covers most of what teams use Jira and Confluence for together, and this template deploys it with its database already wired up.

OpenProject is a large Rails application, and two things matter when hosting it.

The first is the database. OpenProject keeps everything — projects, work packages, wiki pages, time entries, users and permissions — in Postgres. This template provisions one with a volume and passes `DATABASE_URL` as a Railway variable reference, so the credentials are generated at deploy time rather than written into a config file.

The second is first boot. OpenProject runs its migrations and seeds the default roles, types, statuses and workflows before it answers a request, and that takes several minutes on the first deploy. The service will look unresponsive while it happens. It only happens once; later deploys reuse the migrated database.

`SECRET_KEY_BASE` signs sessions and is generated for you. `OPENPROJECT_HOST__NAME` is set to the public domain so generated links and email point somewhere real.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| openproject-railway | [Amritasha/openproject-railway](https://github.com/Amritasha/openproject-railway) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `SECRET_KEY_BASE` | openproject-railway | (secret) |
| `POSTGRES_DB` | Postgres | railway |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/openproject/assets`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other · **Languages:** Dockerfile

[View on Railway →](https://railway.com/deploy/openproject-1)
