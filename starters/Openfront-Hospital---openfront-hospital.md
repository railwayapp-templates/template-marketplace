# Deploy Openfront Hospital on Railway

Opensource Epic alternative based on Next.js and Keystone.js

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openfront-hospital)

## About

Openfront Hospital is a self-hostable care-booking and hospital-operations application. Visitors can explore care services and providers, request appointments, and complete intake. Staff coordinate registration, scheduling, patient records, encounters, inpatient capacity, clinical fulfillment, claims, communication, and reporting.

This template provisions the application from [its GitHub repository](https://github.com/openshiporg/openfront-hospital), PostgreSQL, and a private native Railway Bucket named `Storage`. The database starts empty; no demo records or reusable credentials are included. Initialize the application using the repository's onboarding instructions after deployment.

`DATABASE_URL` references Postgres and the five `S3_*` variables reference the Storage bucket. Generated per deployment: `SESSION_SECRET`.

The app gets a Railway-generated public domain. No custom domains are included.

### Admin Dashboard
Manage patients, inpatient, registration, appointments, operational fabric, store settings, clinical operations, schedules, intake, clinical fulfillment, encounters, care queue through dedicated dashboard workspaces and permission-controlled data screens.

### Storefront
Public routes include `/care`, `/providers`, `/book`, appointment-type booking pages, and `/intake`. Intake access and appointment requests are separate from staff access to clinical records.

### Registration & Care Coordination
Maintain patient identity and coverage, registration, appointment types, provider schedules, care queues, intake, consent, and secure patient communication.

### Clinical & Inpatient Operations
Coordinate encounters, admissions, beds and reservations, care plans, medical orders, prescriptions, laboratory records, procedures, specimens, and episode closure workflows.

### Billing & Data Governance
Track claims and claim versions, patient payments and refunds, inventory, integration delivery, portability, retention, record holds, and clinical audit events. Software workflows do not establish clinical, privacy, or regulatory certification.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| openfront-hospital | [openshiporg/openfront-hospital](https://github.com/openshiporg/openfront-hospital) | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_DB` | Postgres | railway |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |
| `SESSION_SECRET` | openfront-hospital | (secret) |
| `S3_SECRET_ACCESS_KEY` | openfront-hospital | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `next start`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** TypeScript, JavaScript, PLpgSQL, CSS

[View on Railway →](https://railway.com/deploy/openfront-hospital)
