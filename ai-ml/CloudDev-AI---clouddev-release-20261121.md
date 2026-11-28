# Deploy CloudDev AI on Railway

Deploy and Host CloudDev AI on Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/clouddev-release-20261121)

## About

CloudDev AI deploys a private, single-user development workspace. It runs
code-server, key-only OpenSSH, CloudCLI, Codex CLI, Claude Code, Forgejo, and
OmniRoute as a Railway project. Persistent volumes hold project files, Git
repositories, provider configuration, and recoverable agent-session history.
The template needs no input. Owners connect their own provider accounts after
deployment and can add an SSH public key later for desktop VS Code.

CloudDev AI keeps the editor, terminal agents, and CloudCLI mobile interface in
one always-on workspace service. VS Code Desktop connects through an explicit
Railway TCP proxy. Browser VS Code and CloudCLI use the same project files and
supported provider-session history. Separate Forgejo, PostgreSQL, and
OmniRoute services provide private Git hosting, metadata storage, and model
routing. The workspace uses a persistent volume and one replica. Railway
restarts stop active processes, so only sessions supported by an upstream
agent can be resumed after a restart. Provider accounts and keys are not
included. Each owner connects their account through the authenticated
OmniRoute dashboard and gives coding agents only a scoped inference key.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| clouddev-router | [Schero94/clouddev-ai-sovereign-workspace](https://github.com/Schero94/clouddev-ai-sovereign-workspace) | Database |
| clouddev-postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| clouddev-git | [Schero94/clouddev-ai-sovereign-workspace](https://github.com/Schero94/clouddev-ai-sovereign-workspace) (root: services/forgejo) | TCP service |
| clouddev-ide | [Schero94/clouddev-ai-sovereign-workspace](https://github.com/Schero94/clouddev-ai-sovereign-workspace) | TCP service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | clouddev-router | 20128 | Private OmniRoute port that Railway health-checks. |
| `API_HOST` | clouddev-router | 127.0.0.1 | Keeps the internal OmniRoute API on the loopback interface. |
| `API_PORT` | clouddev-router | 20131 | Internal OmniRoute API port. |
| `DATA_DIR` | clouddev-router | /app/data | OmniRoute data directory on the persistent router volume. |
| `JWT_SECRET` | clouddev-router | (secret) | Independent OmniRoute JWT signing secret. Seal this Railway variable. |
| `APP_LOG_LEVEL` | clouddev-router | warn | OmniRoute log level. Warnings and errors only. |
| `API_KEY_SECRET` | clouddev-router | (secret) | Independent secret used by OmniRoute to protect its API keys. Seal this Railway variable. |
| `DASHBOARD_PORT` | clouddev-router | 20128 | Private OmniRoute dashboard port. The workspace proxies it after sign-in. |
| `APP_LOG_TO_FILE` | clouddev-router | false | Keeps OmniRoute logs out of files on the volume. |
| `MACHINE_ID_SALT` | clouddev-router | - | Independent OmniRoute machine identity salt. Seal this Railway variable. |
| `REQUIRE_API_KEY` | clouddev-router | (secret) | Every inference call must carry an OmniRoute API key. |
| `INITIAL_PASSWORD` | clouddev-router | (secret) | Bootstrap password for OmniRoute's native dashboard login. Read it for first sign-in, change the password, then remove this bootstrap variable. |
| `AUTH_COOKIE_SECURE` | clouddev-router | true | Sends the OmniRoute dashboard cookie over HTTPS only. |
| `ENABLE_REQUEST_LOGS` | clouddev-router | false | Disables storing full request bodies. |
| `OMNIROUTE_BASE_PATH` | clouddev-router | /omniroute | Path under which the workspace serves the OmniRoute dashboard. |
| `PROXY_LOG_INCLUDE_IPS` | clouddev-router | false | Keeps client IP addresses out of proxy logs. |
| `APP_LOG_RETENTION_DAYS` | clouddev-router | 1 | Days OmniRoute keeps application logs. |
| `ARENA_ELO_SYNC_ENABLED` | clouddev-router | false | Disables background downloads of public model rankings. |
| `STORAGE_ENCRYPTION_KEY` | clouddev-router | - | Independent OmniRoute data-encryption key. Seal this Railway variable and preserve it in protected backups. |
| `CALL_LOG_RETENTION_DAYS` | clouddev-router | 1 | Days OmniRoute keeps request metadata. |
| `MODELS_DEV_SYNC_ENABLED` | clouddev-router | false | Disables background downloads of the public model catalogue. |
| `OMNIROUTE_WS_BRIDGE_SECRET` | clouddev-router | (secret) | Independent secret for the private OmniRoute WebSocket bridge. Seal this Railway variable. |
| `PROXY_LOG_FIRST_CHUNK_TIMING` | clouddev-router | false | Disables per-request first-chunk timing logs. |
| `STORAGE_ENCRYPTION_KEY_VERSION` | clouddev-router | v1 | Version label of the OmniRoute storage encryption key. |
| `NEXT_PUBLIC_OMNIROUTE_BASE_PATH` | clouddev-router | /omniroute | Dashboard base path compiled into the OmniRoute web app. |
| `CLOUDDEV_GATEWAY_BOOTSTRAP_SECRET` | clouddev-router | (secret) | Private handoff secret the workspace uses to fetch its own inference key from OmniRoute. Seal this Railway variable. It is not a provider credential. |
| `CALL_LOG_PIPELINE_CAPTURE_STREAM_CHUNKS` | clouddev-router | false | Disables storing streamed response chunks. |
| `POSTGRES_DB` | clouddev-postgres | railway | Name of the default database. |
| `DATABASE_URL` | clouddev-postgres | - | Private connection URL of the managed PostgreSQL service. |
| `POSTGRES_USER` | clouddev-postgres | (secret) | PostgreSQL superuser name. |
| `POSTGRES_PASSWORD` | clouddev-postgres | (secret) | Generated PostgreSQL superuser password. Railway creates a new value per deployment. |
| `PORT` | clouddev-git | 3000 | HTTP port of Forgejo. Railway routes the public domain here. |
| `FORGEJO_ADMIN_EMAIL` | clouddev-git | owner@localhost.invalid | Placeholder email of the first Forgejo administrator. Change it after first sign-in. |
| `FORGEJO_POSTGRES_ROLE` | clouddev-git | clouddev_forgejo | Dedicated PostgreSQL role that Forgejo runs as. |
| `FORGEJO_ADMIN_PASSWORD` | clouddev-git | (secret) | Bootstrap password for the initial Forgejo administrator. Read it for first sign-in, then change the account password and remove or seal the bootstrap variable. |
| `FORGEJO_ADMIN_USERNAME` | clouddev-git | (secret) | Username of the first Forgejo administrator. |
| `FORGEJO__database__HOST` | clouddev-git | - | Private PostgreSQL address. Railway fills this reference. |
| `FORGEJO_POSTGRES_DATABASE` | clouddev-git | forgejo | Database that holds Forgejo's data. |
| `FORGEJO_POSTGRES_PASSWORD` | clouddev-git | (secret) | Password for Forgejo's dedicated PostgreSQL role. Seal this Railway variable. |
| `FORGEJO__database__DB_TYPE` | clouddev-git | postgres | Forgejo stores its data in the managed PostgreSQL service. |
| `FORGEJO_POSTGRES_ADMIN_HOST` | clouddev-git | - | PostgreSQL address used once to create the dedicated Forgejo role. |
| `FORGEJO_POSTGRES_ADMIN_PORT` | clouddev-git | - | PostgreSQL port used once to create the dedicated Forgejo role. |
| `FORGEJO_POSTGRES_ADMIN_USER` | clouddev-git | (secret) | PostgreSQL superuser reference used only for the one-time role setup. |
| `FORGEJO__server__DISABLE_SSH` | clouddev-git | false | Keeps Git over SSH available through the TCP proxy. |
| `FORGEJO_POSTGRES_ADMIN_DATABASE` | clouddev-git | - | Maintenance database used once to create the Forgejo database. |
| `FORGEJO_POSTGRES_ADMIN_PASSWORD` | clouddev-git | (secret) | PostgreSQL superuser password reference used only for the one-time role setup. |
| `FORGEJO__server__SSH_LISTEN_PORT` | clouddev-git | 2222 | Internal SSH port behind the Railway TCP proxy. |
| `FORGEJO__server__START_SSH_SERVER` | clouddev-git | true | Runs Forgejo's built-in SSH server for Git. |
| `FORGEJO__repository__DEFAULT_PRIVATE` | clouddev-git | private | New repositories are private by default. |
| `FORGEJO__service__REQUIRE_SIGNIN_VIEW` | clouddev-git | true | Requires sign-in before any repository page is visible. |
| `FORGEJO__service__DISABLE_REGISTRATION` | clouddev-git | true | Blocks public sign-up. CloudDev AI is single-user. |
| `PORT` | clouddev-ide | 8080 | HTTP port of the workspace gateway. Railway routes the public domain here. |
| `POSTGRES_HOST` | clouddev-ide | - | Address the launchpad probes for PostgreSQL health. No database credential reaches the workspace. |
| `POSTGRES_PORT` | clouddev-ide | - | Port the launchpad probes for PostgreSQL health. |
| `GIT_PUBLIC_URL` | clouddev-ide | - | Public Forgejo domain shown on the launchpad. |
| `GIT_PRIVATE_HOST` | clouddev-ide | - | Address the launchpad probes for Forgejo health. |
| `GIT_PRIVATE_PORT` | clouddev-ide | 3000 | Port the launchpad probes for Forgejo health. |
| `IDE_PRIVATE_HOST` | clouddev-ide | 127.0.0.1 | Address the launchpad probes for workspace health. |
| `IDE_PRIVATE_PORT` | clouddev-ide | 8080 | Port the launchpad probes for workspace health. |
| `GIT_SSH_PROXY_HOST` | clouddev-ide | - | Public TCP proxy host for Git over SSH. |
| `GIT_SSH_PROXY_PORT` | clouddev-ide | - | Public TCP proxy port for Git over SSH. |
| `ROUTER_PRIVATE_HOST` | clouddev-ide | - | Address the launchpad probes for OmniRoute health. |
| `ROUTER_PRIVATE_PORT` | clouddev-ide | 20128 | Port the launchpad probes for OmniRoute health. |
| `SSH_AUTHORIZED_KEYS` | clouddev-ide | - | Optional. Leave empty for iPad, phone, and browser use. To connect desktop VS Code Remote-SSH later, add one or more Ed25519 public keys, one per line. Never enter a private key. |
| `CODE_SERVER_PASSWORD` | clouddev-ide | (secret) | Password for the authenticated workspace browser sign-in. Read this once during deployment, store it safely, then seal the Railway variable. |
| `CLOUDDEV_FORGEJO_HOST` | clouddev-ide | - | Private address of the Forgejo service. Railway fills this reference. |
| `CLOUDDEV_FORGEJO_PORT` | clouddev-ide | 3000 | Private Forgejo HTTP port. |
| `CLOUDDEV_OMNIROUTE_HOST` | clouddev-ide | - | Private address of the OmniRoute service. Railway fills this reference. |
| `CLOUDDEV_OMNIROUTE_PORT` | clouddev-ide | 20128 | Private OmniRoute dashboard and API port. |
| `CLOUDDEV_OMNIROUTE_BASE_URL` | clouddev-ide | http://127.0.0.1:20129 | Local scoped inference proxy that coding agents call. Keep this value. |
| `CLOUDDEV_OMNIROUTE_PROXY_PORT` | clouddev-ide | 20129 | Local port of the scoped inference proxy inside the workspace. |
| `CLOUDDEV_WORKSPACE_AUTH_SECRET` | clouddev-ide | (secret) | Independent signing secret for workspace cookies and the private Caddy authentication check. Seal this Railway variable. |
| `CLOUDDEV_GATEWAY_BOOTSTRAP_SECRET` | clouddev-ide | (secret) | Reference to the router handoff secret. The workspace uses it once to fetch its own scoped inference key. |

## Configuration

- **Healthcheck:** `/omniroute/healthz`
- **Volume:** `/app/data`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/healthz`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 2222
- **Volume:** `/var/lib/gitea`
- **Healthcheck:** `/healthz`
- **Volume:** `/workspace`

**Category:** AI/ML · **Languages:** JavaScript, Go, Shell, Dockerfile, Python, HTML, CSS, TypeScript

[View on Railway →](https://railway.com/deploy/clouddev-release-20261121)
