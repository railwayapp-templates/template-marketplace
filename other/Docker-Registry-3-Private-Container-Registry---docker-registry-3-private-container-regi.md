# Deploy Docker Registry 3 Private Container Registry on Railway

Private image registry with login, Bucket storage, deletes and weekly GC.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/docker-registry-3-private-container-regi)

## About

Docker Registry (the CNCF Distribution project) is the open-source server behind private container image registries. This template runs Registry 3.1 with a password login, image storage in a Railway Bucket, image deletion enabled and a weekly garbage-collection job, so you can `docker push` and `docker pull` your own images over HTTPS.

> Community template, not affiliated with Docker, Inc. or the CNCF Distribution project.

A registry stores image layers (blobs) and manifests and speaks the OCI distribution API that Docker, Podman, containerd, Kubernetes and CI systems use. Self-hosting one gives you private images without per-seat pricing or pull limits.

On Railway the registry is stateless: layers and manifests live in a Railway Bucket through the S3 storage driver, so redeploys never lose images and you can add replicas. Pulls are redirected to short-lived signed Bucket links, so large layers download straight from storage. Login uses htpasswd with a bcrypt hash generated at start from the template variables. Deleting a tag only removes the reference; the **Registry GC** cron job deletes unreferenced layers every Sunday at 04:00 UTC to free space.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Registry GC | [baranberkay96/docker-registry-railway](https://github.com/baranberkay96/docker-registry-railway) (branch: main) (root: /services/registry) | Worker |
| Registry | [baranberkay96/docker-registry-railway](https://github.com/baranberkay96/docker-registry-railway) (branch: main) (root: /services/registry) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `ROLE` | Registry GC | gc | Process role: gc (garbage collection, then exit). |
| `S3_BUCKET` | Registry GC | - | Railway Bucket that stores image layers and manifests. |
| `S3_REGION` | Registry GC | - | Railway Bucket region. |
| `S3_ENDPOINT` | Registry GC | - | Railway Bucket S3 endpoint. |
| `S3_ACCESS_KEY_ID` | Registry GC | - | Railway Bucket access key. |
| `S3_SECRET_ACCESS_KEY` | Registry GC | (secret) | Railway Bucket secret key. |
| `PORT` | Registry | 5000 | Registry HTTP port (public domain target and healthcheck). |
| `ROLE` | Registry | registry | Process role: registry. |
| `S3_BUCKET` | Registry | - | Railway Bucket that stores image layers and manifests. |
| `S3_REGION` | Registry | - | Railway Bucket region. |
| `S3_ENDPOINT` | Registry | - | Railway Bucket S3 endpoint. |
| `S3_ACCESS_KEY_ID` | Registry | - | Railway Bucket access key. |
| `REGISTRY_PASSWORD` | Registry | (secret) | Password for docker login, generated at deploy. 16-72 characters without spaces; anything else locks the registry. |
| `REGISTRY_USERNAME` | Registry | (secret) | User name for docker login (letters, digits, . _ -). |
| `REGISTRY_HTTP_SECRET` | Registry | (secret) | Secret that signs upload state; keep it stable across redeploys and replicas. |
| `S3_SECRET_ACCESS_KEY` | Registry | (secret) | Railway Bucket secret key. |
| `REGISTRY_DISABLE_REDIRECT` | Registry | false | false = clients download layers directly from the Bucket via signed links (faster, no proxy egress); true = through the registry. |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other · **Tags:** docker, registry, container-registry, oci, distribution · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/docker-registry-3-private-container-regi)
