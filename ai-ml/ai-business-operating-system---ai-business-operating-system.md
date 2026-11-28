# Deploy ai-business-operating-system on Railway

Deploy fully functional AI Business OS with Supabase

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ai-business-operating-system)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ai-business-operating-system)

Stellar is a self-hosted AI business operating system: ERP records and documents
(products, CRM, quotes, invoices, payments, expenses, banking), a POS workspace,
team roles, PDF financial reports, and 15 AI business agents that read your own
data. This template runs the public Stellar container on Railway and connects it
to your Supabase project for Postgres, Auth, and Storage.

Hosting Stellar means running one stateless Next.js container connected to your
Supabase project. Railway pulls the public image and runs a pre-deploy job that
applies Prisma migrations, seeds RBAC roles, creates the root admin, and creates
the storage buckets and policies with default fonts/logo, then starts the server
behind HTTPS. You provide seven values: Supabase URL, anon key, the service-role
key, the session-pooler `DATABASE_URL`, the `DIRECT_URL`, and the root admin
email/password. Supabase
provides Postgres, authentication, password reset, and file storage; Railway
provides the container, domain, healthchecks, logs, and scaling. No Railway
database or volume is needed.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| main | `ghcr.io/app-corp/stellar:latest` | Worker |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `BOOTSTRAP_ADMIN_PASSWORD` | (secret) |
| `BOOTSTRAP_ADMIN_RESET_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/api/health`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/ai-business-operating-system)
