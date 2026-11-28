# Deploy Mercur (Self-Hosted Multi-Vendor Marketplace on Medusa) on Railway

Self-hosted multi-vendor marketplace on Medusa: admin and seller panels.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mercur-multi-vendor-marketplace)

## About

![Mercur, the open-source multi-vendor marketplace](https://raw.githubusercontent.com/mercurjs/mercur/main/apps/vendor/public/logo.svg)

Mercur is an open-source multi-vendor marketplace platform built on **Medusa**, the commerce engine with 36,000+ GitHub stars. It gives you a marketplace backend with an operator admin panel, a vendor panel where sellers manage their own products and orders, and the APIs for your storefront. This template deploys Mercur on Railway as a server and worker pair with Postgres, Redis and object storage for product images. Sharetribe's Live plan is $199–259/month. Your own Mercur marketplace runs for about $15–30/month, with no transaction fees and full control over the code.

---

A multi-vendor marketplace is much more than a store. Vendors need their own logins, catalogues, orders and payouts; the operator needs commission rules, approvals and oversight; and the backend needs background jobs for events, emails and imports. Mercur adds all of that on top of Medusa's commerce engine. However, it publishes no ready-made image: you scaffold a project and build it yourself, and its default setup expects tools and a file layout that most hosts don't provide.

This template packages a working build. It pins the dependencies that break with npm, stores uploads in object storage so the server and worker see the same files, trusts Railway's proxy correctly, and adds security headers to the panels. On Railway, the server gets HTTPS automatically, Postgres and Redis run on the private network, and the first admin is created at deploy time.

**No storefront is included.** You get the backend, the admin panel and the vendor panel. Connect your own storefront (for example a Next.js app) to the Store API, or use the API from a mobile app.

**Demo data on first boot.** The server seeds a demo marketplace with three sample sellers, using a generated password rather than upstream's hard-coded one. Set `MERCUR_SEED_DEMO_DATA=false` before the first deploy to start empty.

Typical cost: **~$15–30/month** on Railway for the server, worker, Postgres, Redis and storage. Sharetribe Live costs $199/month billed yearly, or $259 monthly.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Redis | `redis:8.2` | Database |
| mercur-worker | [gridalpha/mercur-railway](https://github.com/gridalpha/mercur-railway) | Worker |
| mercur-server | [gridalpha/mercur-railway](https://github.com/gridalpha/mercur-railway) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Database created on first boot |
| `DATABASE_URL` | Postgres | - | Private connection string |
| `POSTGRES_USER` | Postgres | (secret) | Superuser created on first boot |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Superuser password, read by the server |
| `REDISHOST` | Redis | - | Data panel alias, not read by the server |
| `REDISPORT` | Redis | 6379 | Data panel alias, not read by the server |
| `REDISUSER` | Redis | default | Data panel alias, not read by the server |
| `REDIS_URL` | Redis | - | Private connection string |
| `REDISPASSWORD` | Redis | (secret) | Data panel alias, not read by the server |
| `REDIS_PASSWORD` | Redis | (secret) | Auth password, read by the server |
| `PORT` | mercur-worker | 9000 | Health check port, no public domain |
| `REDIS_URL` | mercur-worker | - | Events, workflows and locking |
| `S3_BUCKET` | mercur-worker | - | Uploads bucket name |
| `S3_REGION` | mercur-worker | - | Bucket region |
| `JWT_SECRET` | mercur-worker | (secret) | Must match the server |
| `S3_ENDPOINT` | mercur-worker | - | Object storage endpoint |
| `DATABASE_URL` | mercur-worker | - | Postgres connection string |
| `NODE_OPTIONS` | mercur-worker | --max-old-space-size=4096 | Node heap ceiling |
| `COOKIE_SECRET` | mercur-worker | (secret) | Must match the server |
| `S3_ACCESS_KEY_ID` | mercur-worker | - | Bucket access key |
| `MERCUR_VENDOR_URL` | mercur-worker | - | Vendor hub URL |
| `MEDUSA_WORKER_MODE` | mercur-worker | worker | Runs jobs, subscribers and workflows |
| `MERCUR_BACKEND_URL` | mercur-worker | - | Public origin of the server |
| `S3_SECRET_ACCESS_KEY` | mercur-worker | (secret) | Bucket secret key |
| `PORT` | mercur-server | 9000 | HTTP listening port |
| `REDIS_URL` | mercur-server | - | Events, workflows and locking |
| `S3_BUCKET` | mercur-server | - | Uploads bucket name |
| `S3_REGION` | mercur-server | - | Bucket region |
| `JWT_SECRET` | mercur-server | (secret) | Signs API tokens |
| `S3_ENDPOINT` | mercur-server | - | Object storage endpoint |
| `DATABASE_URL` | mercur-server | - | Postgres connection string |
| `NODE_OPTIONS` | mercur-server | --max-old-space-size=4096 | Node heap ceiling |
| `COOKIE_SECRET` | mercur-server | (secret) | Signs session cookies |
| `S3_ACCESS_KEY_ID` | mercur-server | - | Bucket access key |
| `MERCUR_VENDOR_URL` | mercur-server | - | Vendor hub URL |
| `MEDUSA_ADMIN_EMAIL` | mercur-server | admin@example.com | First administrator email |
| `MEDUSA_WORKER_MODE` | mercur-server | server | Serves HTTP and runs migrations |
| `MERCUR_BACKEND_URL` | mercur-server | - | Public origin, also read at build |
| `S3_SECRET_ACCESS_KEY` | mercur-server | (secret) | Bucket secret key |
| `MEDUSA_ADMIN_PASSWORD` | mercur-server | (secret) | First administrator password |
| `MERCUR_SEED_SELLER_PASSWORD` | mercur-server | (secret) | Password for seeded demo vendors |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other · **Languages:** TypeScript, JavaScript, Dockerfile, Shell, HTML

[View on Railway →](https://railway.com/deploy/mercur-multi-vendor-marketplace)
