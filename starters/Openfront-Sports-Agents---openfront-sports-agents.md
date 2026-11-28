# Deploy Openfront Sports Agents on Railway

Opensource Salesforce alternative based on Next.js and Keystone.js

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openfront-sports-agents)

## About

Openfront Sports Agents is a self-hostable back office for athlete representation agencies. Agents track recruiting and representation agreements, playing contracts by year, endorsement deals with deliverables, and the commission and client trust money that follows them. Commission is earned when the athlete is paid, not when a deal is signed.

This template provisions the application from [its GitHub repository](https://github.com/openshiporg/openfront-sports-agents), PostgreSQL, and a private native Railway Bucket named `Storage`. The database starts empty; no demo records or reusable credentials are included. After deployment, open `/dashboard/init` to create the first admin, then load the complete or basic setup template from the sidebar.

`DATABASE_URL` references Postgres and the five `S3_*` variables reference the Storage bucket. Generated per deployment: `CRON_SECRET`, `SESSION_SECRET`. Other references: `SMTP_STORE_LINK`. Defaults: `NODE_ENV=production`, `PUBLIC_SIGNUPS_ALLOWED=false`.

Optional and blank until you configure the provider: `NEXT_PUBLIC_STRIPE_KEY`, `SMTP_FROM`, `SMTP_HOST`, `SMTP_PASSWORD`, `SMTP_PORT`, `SMTP_USER`, `STRIPE_PUBLISHABLE_KEY`, `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`.

The app gets a Railway-generated public domain on port 8080. No custom domains are included.

### Admin Dashboard
A Money overview shows receivables, expected 90-day commission, overdue payments, deliverables, and expirations. Staff work from Clients (roster and a nine-tab athlete detail), a Recruiting board, Contracts, Endorsements, Commissions, Trust, Brands and contacts, Tasks, Certifications, Payment providers, and Settings. Permissions are role checkboxes.

### Public Site
Published athletes are listed with a brand inquiry form that creates a contact, an interaction, and a follow-up task. Clients look up an invoice by email and invoice number and pay it by card through Stripe.

### Contracts & Endorsements
- Representation agreements with a union fee cap and one active agreement per athlete and scope.
- Playing contracts with contract years, incentives, and generated payment schedules.
- Endorsement deals with dated deliverables and an exclusivity conflict check.

### Commissions & Trust
- Commission accrues when the athlete is paid, using integer cents and basis points.
- Commission invoices with snapshot lines, an append-only commission ledger with one-time reversals, and agent splits.
- Client trust accounts with an audited entry ledger.
- Refunds above an agency threshold require approval.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| openfront-sports-agents | [openshiporg/openfront-sports-agents](https://github.com/openshiporg/openfront-sports-agents) | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_DB` | Postgres | railway |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |
| `NODE_ENV` | openfront-sports-agents | production |
| `SMTP_USER` | openfront-sports-agents | (secret) |
| `CRON_SECRET` | openfront-sports-agents | (secret) |
| `SMTP_PASSWORD` | openfront-sports-agents | (secret) |
| `SESSION_SECRET` | openfront-sports-agents | (secret) |
| `STRIPE_SECRET_KEY` | openfront-sports-agents | (secret) |
| `S3_SECRET_ACCESS_KEY` | openfront-sports-agents | (secret) |
| `STRIPE_WEBHOOK_SECRET` | openfront-sports-agents | (secret) |
| `PUBLIC_SIGNUPS_ALLOWED` | openfront-sports-agents | false |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `npm run migrate && next start`
- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** TypeScript, JavaScript, CSS

[View on Railway →](https://railway.com/deploy/openfront-sports-agents)
