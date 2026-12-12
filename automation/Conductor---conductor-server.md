# Deploy Conductor on Railway

Netflix-born durable workflow and AI agent orchestration, UI with login

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/conductor-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/conductor-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=conductor)

[Conductor](https://github.com/conductor-oss/conductor) is the open-source durable workflow and AI agent orchestration engine created at Netflix: define workflows as JSON (or in code with the Python, Java, Go, JavaScript and C# SDKs), and Conductor runs every step, retries what fails, waits days for a person or a signal without holding a thread, and resumes after any crash or deploy from the last completed step. This template runs Conductor OSS from the official image, UI included, on its own Postgres, with a login in front of everything.

- **A login in front.** Conductor OSS has no authentication: anyone who can reach it can start, change or delete workflows. Here the public domain is guarded by a password (HTTP basic auth) covering the UI, the REST API, Swagger and the metrics; only `/healthz` answers without it. The user is `CONDUCTOR_USER`, the password a generated `CONDUCTOR_PASSWORD`. Requests another website triggers from a signed-in browser are refused.
- **Two services, nothing else.** **Conductor** (the server and the UI) and **Postgres**, which holds the workflow state, the task queues, the search index behind the Executions page and large payloads. No Elasticsearch, no Redis.
- **Workers inside the project skip the login.** A worker running as another service in the same Railway project talks to `http://conductor.railway.internal:8080/api` over the private network.
- **Durable.** Workflow definitions, running and finished executions and queued tasks live in Postgres; uploaded task files on a volume. Redeploys and restarts resume work where it stopped.
- **A clear page instead of a crash loop.** A short password, a malformed `DATABASE_URL`, a database that refuses the password or too little memory gives a page saying what to fix, and the deploy stays up.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Conductor | [two-workspaces/conductor](https://github.com/two-workspaces/conductor) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Conductor | 5000 | Public port: the UI and API behind the login. Leave it at 5000 (8080 is the server's private API port). |
| `DATABASE_URL` | Conductor | - | Postgres connection for workflows, queues and the search index, wired to the bundled Postgres; leave as is. |
| `CONDUCTOR_USER` | Conductor | (secret) | User name for the login in front of the UI and the API (HTTP basic auth). |
| `OPENAI_API_KEY` | Conductor | (secret) | Optional: OpenAI key for Conductor's built-in LLM tasks (LLM_CHAT_COMPLETE and friends). |
| `ANTHROPIC_API_KEY` | Conductor | (secret) | Optional: Anthropic key for Conductor's built-in LLM tasks. |
| `CONDUCTOR_PASSWORD` | Conductor | (secret) | Password for that login (12+ characters), generated at deploy. Conductor has no login of its own, so this protects every workflow; change it here and redeploy. |
| `POSTGRES_DB` | Postgres | conductor | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Automation · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/conductor-server)
