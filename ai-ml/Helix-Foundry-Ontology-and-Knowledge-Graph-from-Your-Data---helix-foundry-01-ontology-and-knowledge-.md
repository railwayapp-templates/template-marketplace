# Deploy Helix Foundry Ontology and Knowledge Graph from Your Data on Railway

Connect databases and documents; an AI agent maps them into one graph.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/helix-foundry-01-ontology-and-knowledge-)

## About

Helix Foundry is HelixDB's open-source (Apache-2.0) app for turning company data into one graph: connect databases, tools and documents, let an agent draft an ontology over them, load it into HelixDB, then explore it and ask questions with cited answers. This community template runs Foundry's 0.1 release images with a password-protected URL and the Acme Corp sample.

Upstream ships Foundry as software for your own computer: no sign-in, one owner, seven containers sharing a network namespace, and a site that answers only `localhost:3000`. This template rebuilds that stack for Railway's private network. A gateway asks for a generated password before anything reaches the app and presents each request to it as localhost. Foundry and its ontology agent share one container and volume, as they share a pod upstream. HelixDB, MySQL and an S3-compatible store (SeaweedFS) run as their own services with volumes. Secrets are generated at deploy. The Acme Corp sample database is wired in, so "Use the sample" works once you add an AI key.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Site | [baranberkay96/helix-foundry-railway](https://github.com/baranberkay96/helix-foundry-railway) (branch: main) (root: /services/site) | Worker |
| HelixDB | `ghcr.io/helixdb/helixdb:v0.0.14@sha256:1470a3bce07866367f1d2a5b250ec9c3244d62356ac27d537023ef5492a8f62a` | Database |
| Acme DB | [baranberkay96/helix-foundry-railway](https://github.com/baranberkay96/helix-foundry-railway) (branch: main) (root: /services/acme-db) | Database |
| Foundry | [baranberkay96/helix-foundry-railway](https://github.com/baranberkay96/helix-foundry-railway) (branch: main) (root: /services/foundry) | Database |
| MySQL | `mysql:8.0.46@sha256:7dcddc01f13bab2f15cde676d44d01f61fc9f99fe7785e86196dfc07d358ae2b` | Database |
| Storage | [baranberkay96/helix-foundry-railway](https://github.com/baranberkay96/helix-foundry-railway) (branch: main) (root: /services/storage) | Web service |
| Gateway | [baranberkay96/helix-foundry-railway](https://github.com/baranberkay96/helix-foundry-railway) (branch: main) (root: /services/gateway) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Site | 3000 | Port the web app listens on (healthcheck). |
| `HOSTNAME` | Site | :: | Bind address of the Next.js server (:: = IPv4 and IPv6 on the private network). |
| `FOUNDRY_ORIGIN` | Site | http://localhost:3000 | The origin the web app believes it is served at. Keep it: the local build accepts only loopback origins, and the Gateway presents every request as localhost:3000. |
| `HELIX_WFE_ORIGIN` | Site | - | Foundry API on the private network; the web app's /papi forwards to it with the owner token. |
| `FOUNDRY_SITE_IMAGE` | Site | ghcr.io/helixdb/foundry-site:0.1.3@sha256:ac69e52df43e99b5c49879399f1f20f475a8fcdf7f43e66f27ca6b6b11da74ae | Foundry web app image this service's Docker build starts FROM (HelixDB's release image, unchanged). Upgrade it together with FOUNDRY_IMAGE and FOUNDRY_AGENT_IMAGE on Foundry. |
| `FOUNDRY_LOCAL_TOKEN` | Site | (secret) | Owner token the web app sends to Foundry (set on Foundry). |
| `FOUNDRY_SAMPLE_DB_HOST` | Site | - | Host that Use the sample connects to (the Acme DB service), written into the web app at start in place of upstream's acme-db. |
| `NEXT_TELEMETRY_DISABLED` | Site | 1 | No Next.js telemetry. |
| `PORT` | HelixDB | 8080 | Port Railway health-checks (HelixDB's HTTP API). |
| `HELIX_DATA_DIR` | HelixDB | /var/lib/helix | Where HelixDB keeps its database (the volume). |
| `HELIX_HTTP_ADDR` | HelixDB | [::]:8080 | HelixDB's HTTP listener (IPv4 and IPv6 on the private network). It checks no key: never add a public domain or TCP proxy. |
| `HELIX_TELEMETRY_LEVEL` | HelixDB | off | No telemetry, as upstream's compose file runs it. |
| `POSTGRES_DB` | Acme DB | acme | Database holding Acme Corp's sample tables. Keep acme: Foundry's Use the sample connects to it by that name. |
| `DATABASE_URL` | Acme DB | - | Superuser connection string (private network). |
| `ACME_DB_IMAGE` | Acme DB | ghcr.io/railwayapp-templates/postgres-ssl:18@sha256:4fc833b43d2aaf6ecc9b18615f5533602b723a32d0e2efe2dae8ca0f7217c863 | Railway Postgres image this service's Docker build starts FROM. |
| `POSTGRES_USER` | Acme DB | (secret) | Superuser created on first boot. |
| `POSTGRES_PASSWORD` | Acme DB | (secret) | Superuser password, generated at deploy. Foundry uses the read-only login acme_reader instead (password acme, built into the web app; made-up data, private network only). |
| `PORT` | Foundry | 8083 | Port of Foundry's health listener, which Railway health-checks (/readyz). The API listens on 8081 (private). |
| `HELIX_DB_DSN` | Foundry | - | Foundry's MySQL database (Go DSN). Foundry migrates it at every start. |
| `FOUNDRY_IMAGE` | Foundry | ghcr.io/helixdb/foundry:0.1.2@sha256:5adf4ca93c2b53661275ff3b9a4c5054d8ee42acfa569c4dcbfd2c8b6b27ba62 | Foundry backend image the foundry binary and its config are copied from at build (HelixDB's release, unchanged). |
| `OPENAI_API_KEY` | Foundry | (secret) | Optional. An OpenAI API key, used when ANTHROPIC_API_KEY is empty. Leave empty to choose in Settings > AI models. |
| `ANTHROPIC_API_KEY` | Foundry | (secret) | Optional. A Claude API key: Foundry then drafts, reads documents and answers with Claude. Leave empty to choose a provider and enter its key in Settings > AI models instead (stored sealed). |
| `FOUNDRY_S3_SECRET` | Foundry | (secret) | Secret of the store's foundry identity (set on Storage). |
| `FOUNDRY_AGENT_IMAGE` | Foundry | ghcr.io/helixdb/ontology-agent:0.1.1@sha256:d5a543bee8d9f403fa898ad5773b9a3d95b394f31396b36ec2b13448af07faa8 | Ontology agent image this service's Docker build starts FROM (HelixDB's release, unchanged). |
| `FOUNDRY_LOCAL_TOKEN` | Foundry | (secret) | Owner token, generated at deploy: the web app sends it to Foundry, and MCP clients send it as Authorization: Bearer. Whoever has it controls this install; at least 32 characters. |
| `FOUNDRY_WORK_MAX_GB` | Foundry | 2 | GiB of snapshots one draft or one load may unpack into the /work volume (upstream: 6). Keep two of them below the volume size. |
| `FOUNDRY_CONNECTOR_KEY` | Foundry | - | Key that seals every database password and API key given to Foundry, generated at deploy. Never change it: credentials sealed with it become unreadable. Back it up with your data. |
| `HELIX_LOCAL__HELIX_URL` | Foundry | - | HelixDB on the private network: every ontology's loads share it. |
| `HELIX_LOCAL__SITE_ORIGIN` | Foundry | - | Public URL of Foundry (the Gateway): links given to agents start here, and MCP and HTTP Ask answer only for this host. Change it when you add a custom domain. |
| `HELIX_LOCAL__S3__ENDPOINT` | Foundry | - | The S3 store's public URL. Browsers upload documents to URLs Foundry signs for it, so Foundry uses the same public address. |
| `FOUNDRY_STARTUP_WAIT_SECONDS` | Foundry | 600 | Seconds the start waits for MySQL and the store before starting Foundry anyway (keep it below the healthcheck timeout). |
| `MYSQLHOST` | MySQL | - | Railway Private Domain Name. |
| `MYSQLPORT` | MySQL | 3306 | MySQL port. |
| `MYSQLUSER` | MySQL | root | MySQL user, used for the Data panel. |
| `MYSQL_URL` | MySQL | - | URL to connect to MySQL. |
| `MYSQLDATABASE` | MySQL | - | Default database, used for Data panel. |
| `MYSQLPASSWORD` | MySQL | (secret) | Root password, used for Data panel. |
| `MYSQL_DATABASE` | MySQL | railway | Database to be created on image startup (Foundry's tables). |
| `MYSQL_ROOT_PASSWORD` | MySQL | (secret) | Root password for MySQL DB, generated at deploy (letters only: it sits in Foundry's DSN unescaped). |
| `PORT` | Storage | 8333 | Port of the S3 API (public domain target and healthcheck). |
| `FOUNDRY_S3_SECRET` | Storage | (secret) | Secret of the store's one S3 identity, foundry, generated at deploy. Foundry references it. |
| `FOUNDRY_STORAGE_IMAGE` | Storage | chrislusf/seaweedfs:4.47@sha256:ce9e796f1fe6f06968f4c04bdaf8f678dad9c8acdfef3d244133d71bfa6bf882 | SeaweedFS image this service's Docker build starts FROM (the version upstream's compose file pins). |
| `STORAGE_VOLUME_SIZE_MB` | Storage | 256 | Size of each SeaweedFS volume file. Small files fit a 5 GB Railway volume; raise it on large volumes. |
| `STORAGE_ALLOWED_ORIGINS` | Storage | - | Comma-separated origins whose pages may upload (CORS). Add your custom domain here if you give the Gateway one. |
| `PORT` | Gateway | 8080 | Port the gateway listens on (public domain target and healthcheck). |
| `BASIC_AUTH_PASSWORD` | Gateway | (secret) | Password for the browser's sign-in prompt, generated at deploy. Foundry has no sign-in of its own, so this protects the whole install; 12-72 characters; otherwise the site stays locked. |
| `BASIC_AUTH_USERNAME` | Gateway | (secret) | User name for the browser's sign-in prompt. Letters, digits and . _ @ - (anything else falls back to admin). |
| `FOUNDRY_API_UPSTREAM` | Gateway | - | Foundry API (MCP and HTTP Ask) on the private network. |
| `FOUNDRY_GATEWAY_IMAGE` | Gateway | caddy:2.11.9-alpine@sha256:0bbb055bda6793c999bde78b1b5ce3e89f829fb031af2cf50056ea1246559fee | Caddy image this service's Docker build starts FROM (Railway passes it as a build argument). |
| `FOUNDRY_SITE_UPSTREAM` | Gateway | - | Foundry web app on the private network. |
| `FOUNDRY_AGENT_ENDPOINTS` | Gateway | on | on: /mcp and /v1/ontologies/... go straight to Foundry, which requires FOUNDRY_LOCAL_TOKEN as a bearer token (for Claude Code, Cursor and other MCP clients). off: they stay behind the password like the rest. |

## Configuration

- **Healthcheck:** `/ask`
- **Healthcheck:** `/readyz`
- **Volume:** `/var/lib/helix`
- **Volume:** `/var/lib/postgresql/data`
- **Volume:** `/work`
- **Start command:** `docker-entrypoint.sh mysqld --innodb-use-native-aio=0 --disable-log-bin --performance_schema=0 --innodb-buffer-pool-size=256M --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci`
- **Volume:** `/var/lib/mysql`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Healthcheck:** `/_gateway/health`

**Category:** AI/ML · **Tags:** helix-foundry, helixdb, ontology, knowledge-graph, graph-database · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/helix-foundry-01-ontology-and-knowledge-)
