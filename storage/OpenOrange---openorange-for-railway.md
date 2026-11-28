# Deploy OpenOrange on Railway

Self-hosted Cloudflare Workers and Durable Objects on a Rivet Engine.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openorange-for-railway)

## About

OpenOrange runs Cloudflare Workers and Durable Objects on Node.js, with each
Durable Object as a Rivet Actor on a self-hosted Rivet Engine. This template
runs your Worker as a service you can scale with replicas, a private Rivet
Engine to place and store your Durable Objects, and a Railway Bucket for their
durable copy, with every variable configured for you and a starter Worker to
try it.

OpenOrange needs a Rivet Engine, and the Engine needs local disk for recent
writes plus S3-compatible object storage for the durable copy of every Durable
Object. The template runs the Engine on Railway's private network with a
volume at `/var/lib/rivet/log` and a Railway Bucket, and generates the token
that the Worker's nodes use to reach it. The `openorange` service serves the
Worker on a public domain. Each replica is a node of the Engine, which runs
every Durable Object on one node at a time and routes calls to it from any
replica. Nodes create their namespace and node pool on first start, drain on
every deploy, and keep their Durable Objects' data across deploys. Patch
releases of both images install automatically during Railway's nightly update
window.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| rivet-engine | `rivetdev/engine:3.1.1` | Database |
| openorange | `ghcr.io/joeychilson/railway-openorange:1.0` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | rivet-engine | 6420 | Port of the Engine's API, which nodes and Railway's healthcheck call. |
| `RIVET__AUTH__ADMIN_TOKEN` | rivet-engine | (secret) | Admin token for the Engine's API. openorange connects with it. |
| `RIVET__STORAGE__LOG_DIRECTORY` | rivet-engine | /var/lib/rivet/log | The volume, for recent writes and the instance's identity. |
| `RIVET__STORAGE__BALANCING__ENABLED` | rivet-engine | false | Storage balancing, off for one Engine instance. |
| `RIVET__STORAGE__AUTO_PROVISION_PARTITIONS` | rivet-engine | 1 | Storage partitions for one Engine instance. |
| `RIVET__OBJECT_STORAGE__PRIMARY__S3__BUCKET` | rivet-engine | - | Name of the Railway Bucket that holds the durable copy of every Durable Object. |
| `RIVET__OBJECT_STORAGE__PRIMARY__S3__REGION` | rivet-engine | - | Region of the Railway Bucket. |
| `RIVET__OBJECT_STORAGE__PRIMARY__S3__ENDPOINT` | rivet-engine | - | S3 endpoint of the Railway Bucket. |
| `RIVET__OBJECT_STORAGE__READ_FIRST_ATTEMPT_MS` | rivet-engine | 1000 | Milliseconds before a slow Bucket read is tried again. |
| `RIVET__OBJECT_STORAGE__PRIMARY__S3__ACCESS_KEY_ID` | rivet-engine | - | Access key ID for the Railway Bucket. |
| `RIVET__OBJECT_STORAGE__PRIMARY__S3__SECRET_ACCESS_KEY` | rivet-engine | (secret) | Secret access key for the Railway Bucket. |
| `PORT` | openorange | 8080 | Public port for Worker traffic. The template's domain points here. |
| `RIVET_TOKEN` | openorange | (secret) | The Rivet Engine's admin token, which nodes connect with. |
| `RIVET_ENDPOINT` | openorange | - | The Rivet Engine's URL on the private network. |
| `RIVET_NAMESPACE` | openorange | default | Engine namespace for this app's Durable Objects. Created when missing. |
| `ORANGE_WORKER_VARS` | openorange | RAILWAY_REPLICA_ID,RAILWAY_REPLICA_REGION | Comma-separated service variables the Worker gets in env. |
| `ORANGE_WORKER_SECRETS` | openorange | (secret) | Comma-separated service variables the Worker gets in env as secrets. |

## Configuration

- **Healthcheck:** `/health`
- **Volume:** `/var/lib/rivet/log`
- **Healthcheck:** `/cdn-cgi/railway/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Storage

[View on Railway →](https://railway.com/deploy/openorange-for-railway)
