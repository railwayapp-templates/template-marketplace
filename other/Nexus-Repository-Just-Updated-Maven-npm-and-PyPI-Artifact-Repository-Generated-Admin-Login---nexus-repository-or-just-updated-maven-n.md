# Deploy Nexus Repository | (Just Updated) Maven, npm and PyPI Artifact Repository, Generated Admin Login on Railway

Nexus Repository artifact manager for Maven, npm, PyPI, generated admin

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/nexus-repository-or-just-updated-maven-n)

## About

**Built for an LLM agent to deploy and use.** There is nothing to fill in: the admin password is generated at deploy time, anonymous access is off, all state sits on one volume, and the contract below lists every URL and variable name with one script that checks health, auth, a Maven upload and a download.

Nexus Repository is an artifact repository manager: it hosts and proxies Maven, npm, PyPI, NuGet, Docker, Helm, raw files and more, so builds fetch dependencies from your own server and publish their results to it. This template runs Sonatype Nexus Repository Community Edition 3.97 as one service with its embedded database, so it needs no PostgreSQL or Redis.

This template runs one service, built from the official **sonatype/nexus3** `3.97.3` image (pinned by digest) in the public wrapper [bon5co/nexus-railway](https://github.com/bon5co/nexus-railway), with the volume at `/nexus-data`. The wrapper fixes the ownership of the root-owned mount for the service user, makes Jetty listen on the port Railway injects on both IPv4 and IPv6 (so the private network works), and sizes the JVM heap and direct memory from the container memory limit instead of the host's RAM. Set `NEXUS_HEAP_MB` or `NEXUS_DIRECT_MB` to override. The admin password is the generated variable `NEXUS_SECURITY_INITIAL_PASSWORD`, applied on the first boot; anonymous access is disabled.

Things to know before you rely on it:

- **Licence step.** The Community Edition refuses to store or serve components until its End User License Agreement is accepted. This template does not accept it for you. The script below shows the one REST call that records the acceptance as your own decision; read the agreement at https://links.sonatype.com/products/nxrm/ce-eula first.
- **Community limits.** 40,000 components and 100,000 requests per day; past either, adding new components pauses.
- **Memory.** Sonatype recommends 4 GB of RAM or more. A small Railway plan runs it with a small heap; give it a plan with at least 4 GB for real use.
- **One port.** Only the web and REST port is public, so Maven, npm, PyPI and raw repositories work through the domain. A Docker registry needs its own connector port, which a single Railway domain does not expose.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` of the `nexus` service (set `NEXUS_URL` to it, no trailing slash)
- Private URL: `http://nexus.railway.internal:8080`
- Credentials: user `admin`, password in `NEXUS_SECURITY_INITIAL_PASSWORD` (on the `nexus` service)
- Auth: HTTP basic auth with that user and password on `/service/rest/*` and `/repository/*`; anonymous calls get 401
- Health: `GET /service/rest/v1/status` returns 200 with no credentials (about 30 seconds after start; `GET /` also returns 200)

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| nexus | `ghcr.io/bon5co/nexus-railway:3.97.3@sha256:6b125f8055b4c131e049e34463b3ae60c7120d4b8a9dc816a05d1c899cb66a36` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `NEXUS_SECURITY_INITIAL_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/nexus-data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/nexus-repository-or-just-updated-maven-n)
