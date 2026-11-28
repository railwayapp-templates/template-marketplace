# Deploy Dependency-Track on Railway

OWASP Dependency-Track 5: SBOM analysis, known vulnerabilities, one URL

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/dependency-track)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/dependency-track?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=dependency-track)

[OWASP Dependency-Track](https://dependencytrack.org/) tracks what your software is made of. Your CI uploads an SBOM for each build, and Dependency-Track flags components with known vulnerabilities, risky licenses and policy violations across all your projects, and alerts you when a new CVE hits something you ship. This template runs Dependency-Track 5.2.2 with Postgres, sets the admin password on first boot and turns on OSV, so your first SBOM already shows its vulnerabilities.

There are three services: Dependency-Track (the web UI), API and Postgres.

- **One URL.** The UI service proxies `/api` to the API service over Railway's private network. The browser, the REST API and your CI all use the same domain, and the API itself has no public domain.
- **Admin ready on boot.** A fresh Dependency-Track has `admin`/`admin`, and whoever logs in first picks the new password. Here the first boot sets it to a generated password before the API opens to the network, so there is nothing to claim.
- **Findings from the first upload.** Upstream only mirrors the NVD, which matches components by CPE, and most SBOMs identify packages by package URL instead. This template also turns on OSV (Maven, npm, PyPI, Go and NuGet), which matches by package URL and includes the GitHub advisories.
- **Version 5.** This is the new PostgreSQL-only architecture: no Kafka, and no separate workers to run. Database migrations run on every boot, so upgrades apply themselves.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| API | [two-workspaces/dependency-track](https://github.com/two-workspaces/dependency-track) (root: /apiserver) | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |
| Dependency-Track | [two-workspaces/dependency-track](https://github.com/two-workspaces/dependency-track) (root: /frontend) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | API | 8080 | Port the API server listens on - leave as is |
| `DT_DATASOURCE_URL` | API | - | Postgres JDBC URL - private network, leave as is |
| `DTRACK_ADMIN_PASSWORD` | API | (secret) | Admin password, read on first boot - set it on the Dependency-Track service |
| `DT_DATASOURCE_PASSWORD` | API | (secret) | Postgres password - leave as is |
| `DT_DATASOURCE_USERNAME` | API | (secret) | Postgres user - leave as is |
| `POSTGRES_DB` | Postgres | dtrack | Database name |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Auto-generated database password |
| `PORT` | Dependency-Track | 8080 | Port nginx listens on - leave as is |
| `DTRACK_API_URL` | Dependency-Track | - | API server on the private network - /api is proxied there, leave as is |
| `DTRACK_ADMIN_PASSWORD` | Dependency-Track | (secret) | Password for the admin login, set on first boot only - copy it from here to log in, then change it in Dependency-Track |

## Configuration

- **Healthcheck:** `/api/version`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/dependency-track)
