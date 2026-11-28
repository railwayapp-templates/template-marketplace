# Deploy Openfront Gym on Railway

Opensource Mindbody alternative based on Next.js and Keystone.js

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openfront-gym)

## About

Openfront Gym is a self-hostable platform for gyms and fitness studios. It combines a public membership and class-booking site with member accounts and a staff dashboard for schedules, rosters, check-in, billing, personal training, retail sales, and facility operations.

This template provisions the application from [its GitHub repository](https://github.com/openshiporg/openfront-gym), PostgreSQL, and a private native Railway Bucket named `Storage`. The database starts empty; no demo records or reusable credentials are included. Initialize the application using the repository's onboarding instructions after deployment.

`DATABASE_URL` references Postgres and the five `S3_*` variables reference the Storage bucket. Generated per deployment: `QR_CODE_SECRET`, `SESSION_SECRET`. Other references: `NEXTAUTH_URL`. Defaults: `MAIL_ENABLED=false`, `NODE_ENV=production`, `PUBLIC_MEMBER_SIGNUPS_ALLOWED=true`, `PUBLIC_MEMBER_SIGNUP_ORGANIZATION_ID=gym_default_organization`, `PUBLIC_SIGNUPS_ALLOWED=false`, `STOREFRONT_ORGANIZATION_ID=gym_default_organization`, `STRIPE_ENABLED=false`.

Optional and blank until you configure the provider: `SMTP_FROM`, `SMTP_HOST`, `SMTP_PASSWORD`, `SMTP_PORT`, `SMTP_USER`, `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`.

The app gets a Railway-generated public domain. No custom domains are included.

### Admin Dashboard
Manage members, membership plans, class catalogs, instructors, locations, schedules, rosters, and billing. Staff work from dedicated check-in, training, retail, import, operations, and reporting screens.

### Storefront
Visitors can browse memberships, classes, schedules, instructors, facilities, and club policies. Members can review bookings, membership details, profile information, participation terms, and training in their account.

### Memberships & Billing
Membership tiers, subscriptions, payment records, and class-credit ledgers support membership administration. The Stripe integration includes membership checkout, billing-portal access, subscription changes, refunds, and signed payment webhooks. New Stripe charges and email delivery require their respective configuration.

### Classes, Check-In & Training
- Class types, recurring schedules, individual sessions, capacity checks, bookings, cancellations, and waitlists.
- Staff rosters and attendance records.
- Member QR codes, front-desk check-in, and a staff-unlocked kiosk.
- Trainer availability, appointments, coaching assignments, workout logs, and training-credit records.
- Staff-managed training packages issued from recorded settled purchases or verified counter card payments.

### Retail & Facility Operations
Record retail sales, returns, stock entries, and drawer closes. Manage locations, resources, operational notices, and participation policies alongside member operations.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| openfront-gym | [openshiporg/openfront-gym](https://github.com/openshiporg/openfront-gym) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `NODE_ENV` | openfront-gym | production |
| `SMTP_USER` | openfront-gym | (secret) |
| `MAIL_ENABLED` | openfront-gym | false |
| `SMTP_PASSWORD` | openfront-gym | (secret) |
| `QR_CODE_SECRET` | openfront-gym | (secret) |
| `SESSION_SECRET` | openfront-gym | (secret) |
| `STRIPE_ENABLED` | openfront-gym | false |
| `STRIPE_SECRET_KEY` | openfront-gym | (secret) |
| `S3_SECRET_ACCESS_KEY` | openfront-gym | (secret) |
| `STRIPE_WEBHOOK_SECRET` | openfront-gym | (secret) |
| `PUBLIC_SIGNUPS_ALLOWED` | openfront-gym | false |
| `STOREFRONT_ORGANIZATION_ID` | openfront-gym | gym_default_organization |
| `PUBLIC_MEMBER_SIGNUPS_ALLOWED` | openfront-gym | true |
| `PUBLIC_MEMBER_SIGNUP_ORGANIZATION_ID` | openfront-gym | gym_default_organization |
| `POSTGRES_DB` | Postgres | railway |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |

## Configuration

- **Start command:** `npm run migrate && next start`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Starters · **Languages:** TypeScript, JavaScript, CSS, PLpgSQL

[View on Railway →](https://railway.com/deploy/openfront-gym)
