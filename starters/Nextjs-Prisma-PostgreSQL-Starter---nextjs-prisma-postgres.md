# Deploy Next.js + Prisma + PostgreSQL Starter on Railway

Deploy a Next.js app with Prisma ORM and PostgreSQL in one click.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/nextjs-prisma-postgres)

## About

![Next.js logo](https://assets.vercel.com/image/upload/v1662130559/nextjs/Icon_dark_background.png)

Next.js is the React framework with **143,000+ GitHub stars**, and Prisma is the TypeScript ORM with **47,000+** — together they're a common full-stack starting point. This template deploys a Next.js app with Prisma and a PostgreSQL database on Railway, running migrations on every build. Vercel Pro is $20 per seat and still needs a separate database — on Railway, app and Postgres run side by side for a few dollars a month.

---

Serverless Next.js hosting is quick for static pages, but a database-backed app adds connection limits, cold starts and a separate database provider to manage. Running `next start` on a server keeps a warm Prisma connection pool and puts the database next to the app.

On Railway, the build applies Prisma migrations automatically, then compiles Next.js; Postgres runs in the same project, and every push to your fork redeploys both code and schema changes.

**Update it before production.** The starter pins Next.js 13.1 and Prisma 4.9 from 2023 — upgrade both, since newer releases include security fixes. Also point `DATABASE_URL` at `${{Postgres.DATABASE_PRIVATE_URL}}` so database traffic stays on Railway's private network.

Typical cost: **~$3–8/month** on Railway for the app and database. Vercel Pro is $20 per developer seat (Hobby is non-commercial only), plus a database from another provider.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| nextjs | [railwayapp-templates/nextjs-prisma](https://github.com/railwayapp-templates/nextjs-prisma) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:latest` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `DATABASE_URL` | nextjs | - | DATABASE_URL |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database |
| `PGPRIVATEHOST` | Postgres | - | Railway Private Domain |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `DATABASE_PRIVATE_URL` | Postgres | - | URL to connect to Postgres database |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`

**Category:** Starters · **Tags:** typescript, frontend, web · **Languages:** TypeScript, CSS

[View on Railway →](https://railway.com/deploy/nextjs-prisma-postgres)
