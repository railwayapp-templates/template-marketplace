# Deploy receipts on Railway

Receipt photos in, reviewed tax write-offs out.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/receipts)

## About

receipts turns photos or PDFs of receipts into reviewed, categorized expenses with the amount you can write off. OCR reads each image, Claude extracts the fields, and the review page shows where on the image each value came from. You check the read against the image, set the deductible share, and approve.

https://github.com/trevortrinh/receipts

The template creates the whole stack in one project. `web server` runs the API, the job worker, and the web app in one container on a public domain. `ocr worker` runs the OCR service on the private network. Postgres holds the receipts and the job queue, and the `photos` bucket holds the uploaded photos. `phoenix` keeps a trace of every request, job, and Claude call. The template sets every variable except `ANTHROPIC_API_KEY`, which you enter, and generates Phoenix's secrets and admin password. The first build takes a few minutes. When `web server` is online, open its domain and drop in a receipt photo. To read the traces, choose **Traces** in the app's top-right menu and sign in as `admin@localhost` with `PHOENIX_DEFAULT_ADMIN_INITIAL_PASSWORD` from the `phoenix` service's variables. Phoenix then asks for a new password. The app itself has no sign-in. Anyone who has the URL can read your receipts and spend your API key, so keep the URL private or put the service behind your own access control.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| ocr worker | [trevortrinh/receipts](https://github.com/trevortrinh/receipts) (root: apps/ocr) | Worker |
| phoenix | `arizephoenix/phoenix:version-22.1.0` | Web service |
| web server | [trevortrinh/receipts](https://github.com/trevortrinh/receipts) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | ocr worker | 8866 | Port the OCR service listens on. Railway health-checks this port. |
| `PORT` | phoenix | 6006 | The port Phoenix listens on. Railway health-checks this port. |
| `PHOENIX_SECRET` | phoenix | (secret) | Signs Phoenix sign-in sessions. Generated at deploy. |
| `PHOENIX_ADMIN_SECRET` | phoenix | (secret) | Bearer token the web server uses to send traces to Phoenix. Generated at deploy. |
| `PHOENIX_DEFAULT_ADMIN_INITIAL_PASSWORD` | phoenix | (secret) | First password for admin@localhost. Phoenix asks for a new one at first sign-in. Generated at deploy. |
| `PORT` | web server | 3000 | Port the API and web app listen on. |
| `OCR_URL` | web server | - | Private address of the OCR service. |
| `S3_BUCKET` | web server | - | Name of the photos bucket. |
| `S3_REGION` | web server | - | Region of the photos bucket. |
| `WEB_ORIGIN` | web server | - | Public address of the app. Writes from any other origin are refused. |
| `PHOENIX_URL` | web server | - | Public address of Phoenix, used for the Traces link in the app. |
| `S3_ENDPOINT` | web server | - | S3 endpoint of the photos bucket. |
| `DATABASE_URL` | web server | - | Postgres connection string for receipts and the job queue. |
| `PHOENIX_API_KEY` | web server | (secret) | Token sent with traces to Phoenix. Matches the admin secret on the phoenix service. |
| `S3_ACCESS_KEY_ID` | web server | - | Access key ID for the photos bucket. |
| `ANTHROPIC_API_KEY` | web server | (secret) | Your Anthropic API key, used to read each receipt. Create one at platform.claude.com. |
| `S3_SECRET_ACCESS_KEY` | web server | (secret) | Secret access key for the photos bucket. |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | web server | - | Private address of Phoenix, where traces are sent. |
| `POSTGRES_DB` | Postgres | railway | Name of the database created on first start. |
| `DATABASE_URL` | Postgres | - | Connection string for the private network. |
| `POSTGRES_USER` | Postgres | (secret) | User created on first start. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password created on first start. Generated at deploy. |

## Configuration

- **Healthcheck:** `/health`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/root/.phoenix`
- **Healthcheck:** `/api/health`
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML · **Languages:** TypeScript, Python, CSS, Just, HTML, Dockerfile

[View on Railway →](https://railway.com/deploy/receipts)
