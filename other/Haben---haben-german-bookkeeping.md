# Deploy Haben on Railway

German bookkeeping on your own server: e-invoices, EÜR and ELSTER.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/haben-german-bookkeeping)

## About

![Haben logo](https://github.com/Speicherstadt.png)

Haben is an open source **bookkeeping app for German freelancers, sole traders and small GmbH or UG companies**. It covers the whole path from invoice to tax office: e-invoices in ZUGFeRD and XRechnung, receipts, bank reconciliation, EÜR or balance sheet with E-Bilanz, VAT pre-returns and annual returns sent to ELSTER, all built with the GoBD in mind and a DATEV export for your tax adviser. Haben is AGPL-3.0 licensed with about 790 GitHub stars and is labelled Beta by its developers. The app and its documentation are in German. This template runs Haben 0.6.5 with its PostgreSQL 18 database on Railway, with generated secrets, HTTPS and private networking already set up. Lexware Office and sevDesk charge a monthly subscription, roughly €10–€30/month depending on the plan (approximate). Haben on Railway usually costs about $5–10/month for the app and database, and your books stay on your own volumes.

---

Bookkeeping data is some of the most sensitive data a business has. Haben keeps invoices, bank transactions and tax filings on a server you control, without a per-month software subscription.

**E-invoices built in.** Create invoices with a live PDF preview and embed ZUGFeRD or XRechnung data, checked against the KoSIT validator. Credit notes, partial and recurring invoices and dunning are included.

**Receipts and bank matching.** Upload receipts by drag and drop, camera or email. Bank transactions come in by import or automatic fetch, and Haben suggests matches with the reason for each one.

**VAT and ELSTER.** Haben calculates the Umsatzsteuer-Voranmeldung from your bookings, shows where every figure comes from, and sends it via ERiC or as an XML upload to Mein ELSTER.

**EÜR, balance sheet and E-Bilanz.** Freelancers get the Anlage EÜR. A GmbH or UG gets balance sheet, profit and loss and E-Bilanz.

**Built for the GoBD.** Finalised entries are locked by a database trigger, corrections run through reversals, and an audit log records every change.

**Moving from other tools.** Import invoices, receipts, bookings and contacts from Lexware Office, sevDesk and others, then compare each year before you cancel the old subscription.

**Access for your tax adviser.** Give your Steuerberatung a read-only login or hand over a DATEV export.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| haben-db | `ghcr.io/onepush-dev/haben-db:0.6.5` | Database |
| haben | `ghcr.io/onepush-dev/haben:0.6.5` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_PASSWORD` | haben-db | (secret) | Generated password for the haben database user. The app reads it through DATABASE_URL. |
| `DATABASE_URL` | haben | - | Postgres connection string for the app, built from the haben-db service's private address and generated password. |
| `BETTER_AUTH_URL` | haben | - | Public HTTPS address of this app (Railway domain). Passkeys are bound to this address; update it if you add a custom domain. |
| `HABEN_SETUP_CODE` | haben | - | Generated one-time code you enter on /setup to create the owner account. Unused after the first account exists. |
| `BETTER_AUTH_SECRET` | haben | (secret) | Generated secret that signs login sessions. Keep it stable. |
| `HABEN_ENCRYPTION_KEY` | haben | - | Generated 32-byte base64 key that encrypts the ELSTER certificate, bank and API credentials. Back it up separately; without it stored credentials cannot be decrypted. |

## Configuration

- **Volume:** `/var/lib/postgresql`
- **Healthcheck:** `/api/auth/ok`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/haben`

**Category:** Other

[View on Railway →](https://railway.com/deploy/haben-german-bookkeeping)
