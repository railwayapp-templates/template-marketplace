# Deploy open-compute Self-Hosted Workers Platform on Railway

Self-hosted Workers platform with KV, D1, R2, Durable Objects and Queues.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/open-compute-v04-self-hosted-workers-pla)

## About

open-compute is an open-source, self-hosted platform compatible with the Cloudflare Workers API. One daemon runs your module Workers with KV, D1, R2, Durable Objects, Queues, Workflows, Cron Triggers and static assets on a single machine. This community template runs open-compute 0.4 with a persistent volume, generated tokens and an HTTPS URL.

open-compute ships the control plane, a pinned workerd runtime, SQLite metadata and local or S3-compatible object storage as one binary, `ocd`. Hosting it yourself means a Linux machine with durable disk, TLS, three API credentials and a way to route Worker hostnames. This template builds on the official 0.4.0 image, initialises the instance on first boot, keeps all state on a Railway volume and puts a small Caddy proxy in front, so the Dashboard, the `/client/v4` API and your Workers share Railway's domain. It is a community template, not affiliated with Cloudflare or with the open-compute author.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| open-compute | [baranberkay96/open-compute-railway](https://github.com/baranberkay96/open-compute-railway) (branch: main) (root: /services/open-compute) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port of the in-container proxy (public domain and healthcheck). ocd itself listens on 127.0.0.1:8787. |
| `OC_CPU_LIMIT` | auto | Cores ocd sizes its runtime threads for. auto = the container's CPU quota (else nproc), capped at 8; or a number. |
| `OC_DASHBOARD` | true | Serve the operator Dashboard at /operator/ (sign in with the admin token). false disables it. |
| `OC_S3_BUCKET` | - | Bucket name for OC_STORAGE_BACKEND=s3. |
| `OC_S3_PREFIX` | open-compute/system/ | Bucket prefix for platform objects (bundles, assets, snapshots). Disjoint from OC_S3_R2_PREFIX. |
| `OC_S3_REGION` | - | Bucket region for request signing (auto on Railway). |
| `OC_PUBLIC_URL` | - | Public origin of the Dashboard and API (used for Live Tail and Git remote URLs). Set your custom domain here if you add one. |
| `OC_HOST_ROUTES` | - | Optional exact domains: app.example.com=my-worker,api.example.com=api. Add each domain as a custom domain on this service. |
| `OC_PATH_ROUTES` | true | true serves each Worker at {OC_PUBLIC_URL}/w/{worker-name}/ (prefix stripped, X-Forwarded-Prefix set). false turns it off. |
| `OC_PRIVATE_URL` | - | Base URL for other services in this project: API at /client/v4, Workers at /w/{worker}/. Informational. |
| `OC_S3_ENDPOINT` | - | S3 endpoint for OC_STORAGE_BACKEND=s3 (the template's Railway Bucket). Unused in local mode. |
| `OC_API_BASE_URL` | - | Copy into CLOUDFLARE_API_BASE_URL on your laptop or in CI. Informational; not read by the service. |
| `OC_EXTRA_CONFIG` | - | Advanced: extra compute.toml sections (e.g. [ai] backends for AI Search). Must not repeat sections the template renders. |
| `OC_S3_R2_PREFIX` | open-compute/tenant/r2/ | Bucket prefix for the R2 buckets your Workers create. |
| `OC_WORKERS_DOMAIN` | - | Optional wildcard base, e.g. workers.example.com: {worker}.workers.example.com serves that Worker. Add *.workers.example.com as a custom domain. |
| `OC_STORAGE_BACKEND` | local | Object bytes: local = on the volume (default). s3 = the Railway Bucket (experimental). Fixed after the first successful start. |
| `OC_S3_ACCESS_KEY_ID` | - | Bucket access key. Passed to ocd only when OC_STORAGE_BACKEND=s3. |
| `OC_S3_FORCE_PATH_STYLE` | false | false = virtual-hosted requests (current Railway Buckets); true = path style (older buckets, see the Bucket's Credentials tab). |
| `OC_S3_SECRET_ACCESS_KEY` | (secret) | Bucket secret key. Passed to ocd only when OC_STORAGE_BACKEND=s3. |
| `OPEN_COMPUTE_ADMIN_TOKEN` | (secret) | Global admin token: Dashboard sign-in, instance control, metrics. Generated at deploy; changing it rotates it on the next start. |
| `OPEN_COMPUTE_DEPLOYER_TOKEN` | (secret) | Deploy token for cf and CI (CLOUDFLARE_API_TOKEN). Can deploy and manage Workers and resources, not the instance. |
| `OPEN_COMPUTE_READ_ONLY_TOKEN` | (secret) | Read-only API token for monitoring and audits. Must differ from the other two tokens. |

## Configuration

- **Healthcheck:** `/health/ready`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/open-compute`

**Category:** Other · **Tags:** open-compute, workers, serverless, workerd, edge-functions · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/open-compute-v04-self-hosted-workers-pla)
