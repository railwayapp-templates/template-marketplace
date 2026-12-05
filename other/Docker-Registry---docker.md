# Deploy Docker Registry on Railway

Private Docker image registry: password login, HTTPS, delete and cleanup

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/docker)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/docker?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=docker-registry)

[Docker Registry](https://github.com/distribution/distribution) is the open-source server behind private image hosting: you `docker push` images to it and pull them anywhere, the same way you use Docker Hub. This template runs the official registry ([CNCF Distribution](https://distribution.github.io/distribution/)) on Railway behind HTTPS and a password, with images kept on a volume.

This is a community template, not made or supported by Docker, Inc.

A registry needs HTTPS (Docker refuses plain HTTP to anything but localhost), a login, and storage that survives restarts. Railway's domain gives it HTTPS, and this template adds:

- **Password login** from `REGISTRY_USERNAME` and `REGISTRY_PASSWORD`, set at deploy time
- **Images on a volume** at `/var/lib/registry`
- **Deleting images that frees space:** deletes are enabled, and on every start the registry removes layers no image uses (`GC_ON_START`)
- **Uploads that work behind Railway's proxy:** relative upload URLs, so pushes stay on your https address

**Use it:**

```
docker login ‹your-domain›.up.railway.app -u admin
docker tag my-app ‹your-domain›.up.railway.app/my-app:1.0
docker push ‹your-domain›.up.railway.app/my-app:1.0
```

The password is the service's `REGISTRY_PASSWORD` variable. To deploy an image from it on Railway, create a service from that image and add the same user name and password under the service's **Settings > Source > Private registry credentials** (a Pro plan feature on Railway).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Docker Registry | `ghcr.io/two-workspaces/docker-registry:7956fc1` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 5000 | Port the registry listens on. Do not change |
| `GC_ON_START` | true | On every start, remove images no tag points to and the layers they used, freeing space after you delete tags |
| `REGISTRY_PASSWORD` | (secret) | Password for docker login. Anyone with it can push and pull every image |
| `REGISTRY_USERNAME` | (secret) | User name for docker login |
| `REGISTRY_HTTP_SECRET` | (secret) | Signs upload state between requests. Generated; do not change |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/registry`

**Category:** Other

[View on Railway →](https://railway.com/deploy/docker)
