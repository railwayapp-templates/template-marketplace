# Deploy Apache Airflow on Railway

Apache Airflow 3 workflow orchestration: scheduler, triggerer + Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/airflow-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/airflow-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=airflow)

[Apache Airflow](https://github.com/apache/airflow) is the open-source platform for writing, scheduling and monitoring data pipelines as Python code: DAGs of tasks with retries, backfills, sensors and hundreds of provider integrations (Postgres, Snowflake, BigQuery, S3, Slack, dbt and more), watched from a web UI. This template runs Airflow 3 from the official image as its separate production components, the API server, the scheduler, the DAG processor and the triggerer, on its own Postgres, with the admin created for you and your DAGs pulled from a git repo.

- **The real Airflow 3 layout.** Four services from one pinned official image: **Airflow** (the API server: web UI, REST API and the Execution API that tasks report to), **Scheduler** (schedules runs and executes tasks with the LocalExecutor), **DAG Processor** (parses your DAG files) and **Triggerer** (runs deferred tasks such as async sensors without holding a worker slot), plus **Postgres** for the metadata database.
- **Yours from the first second.** The database is migrated and the first admin is created from `AIRFLOW_ADMIN_USERNAME` and a generated `AIRFLOW_ADMIN_PASSWORD` before the API server opens its port. Login uses Airflow's FAB auth manager (users and roles kept in Postgres); there is no default `admin:admin` and no self-registration.
- **DAGs from git.** Point `DAGS_GIT_REPO` at a repository and every Airflow service pulls it as a versioned DAG bundle each minute: push to the branch and the change shows up. Private repos work with a token.
- **Secrets generated.** The Fernet key that encrypts connection passwords and variables, the API secret key and the JWT secret are generated at deploy and shared by reference between the services.
- **Task logs that survive.** Task logs live on a volume on the Scheduler (the API server reads them over the private network) and are pruned after `LOG_RETENTION_DAYS`.
- **A clear page instead of a crash loop.** If a secret, the admin login or the database URL is malformed, or a service has too little memory, the Airflow service shows a page saying what to fix and the other services wait quietly with the reason in their logs.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| DAG Processor | [two-workspaces/airflow](https://github.com/two-workspaces/airflow) | Worker |
| Airflow | [two-workspaces/airflow](https://github.com/two-workspaces/airflow) | Web service |
| Triggerer | [two-workspaces/airflow](https://github.com/two-workspaces/airflow) | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |
| Scheduler | [two-workspaces/airflow](https://github.com/two-workspaces/airflow) | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `AIRFLOW_ROLE` | DAG Processor | dag-processor | Which Airflow component this service runs; leave it at dag-processor. |
| `DATABASE_URL` | DAG Processor | - | Postgres URL, wired to the bundled Postgres; leave as is. |
| `DAGS_GIT_REPO` | DAG Processor | - | Same as the Airflow service's; leave the reference. |
| `DAGS_GIT_TOKEN` | DAG Processor | (secret) | Same as the Airflow service's; leave the reference. |
| `DAGS_GIT_BRANCH` | DAG Processor | - | Same as the Airflow service's; leave the reference. |
| `DAGS_GIT_SUBDIR` | DAG Processor | - | Same as the Airflow service's; leave the reference. |
| `AIRFLOW_API_HOST` | DAG Processor | - | Private address of the Airflow service, where task workers reach the Execution API; leave as is. |
| `AIRFLOW_API_PORT` | DAG Processor | - | Port of the Airflow service; leave as is. |
| `AIRFLOW_BASE_URL` | DAG Processor | - | Same as the Airflow service's; leave the reference. |
| `AIRFLOW_JWT_SECRET` | DAG Processor | (secret) | Same as the Airflow service's; leave the reference. |
| `AIRFLOW_SECRET_KEY` | DAG Processor | (secret) | Same as the Airflow service's; leave the reference. |
| `AIRFLOW_EXAMPLE_DAG` | DAG Processor | - | Same as the Airflow service's; leave the reference. |
| `AIRFLOW_FERNET_SEED` | DAG Processor | - | Same as the Airflow service's; leave the reference. |
| `PORT` | Airflow | 8080 | Port the API server listens on; leave it at 8080. |
| `AIRFLOW_ROLE` | Airflow | api-server | Which Airflow component this service runs; leave it at api-server. |
| `DATABASE_URL` | Airflow | - | Postgres URL, wired to the bundled Postgres; leave as is. |
| `DAGS_GIT_REPO` | Airflow | - | Optional https:// clone URL of a git repo holding your DAGs; every Airflow service pulls it (each minute) as a DAG bundle. |
| `DAGS_GIT_TOKEN` | Airflow | (secret) | Access token for a private DAGS_GIT_REPO (a GitHub fine-grained token with read access to its contents). |
| `DAGS_GIT_BRANCH` | Airflow | main | Branch, tag or commit of DAGS_GIT_REPO to track. |
| `DAGS_GIT_SUBDIR` | Airflow | - | Folder inside the repo that holds the DAGs (empty = the repo root). |
| `AIRFLOW_API_HOST` | Airflow | - | This service's private address, where task workers reach the Execution API; leave as is. |
| `AIRFLOW_API_PORT` | Airflow | - | This service's port; leave as is. |
| `AIRFLOW_BASE_URL` | Airflow | - | Public address of Airflow, with https://. On a custom domain, set it to https://your.domain. |
| `AIRFLOW_JWT_SECRET` | Airflow | (secret) | Signs the tokens of the UI, the REST API and task workers. Generated; shared with the other Airflow services. |
| `AIRFLOW_SECRET_KEY` | Airflow | (secret) | Signs the API server's sessions and the log server's requests. Generated; shared with the other Airflow services. |
| `AIRFLOW_ADMIN_EMAIL` | Airflow | admin@example.com | Email of the first admin. |
| `AIRFLOW_EXAMPLE_DAG` | Airflow | true | Show the template's small railway_example DAG. Set false to hide it. |
| `AIRFLOW_FERNET_SEED` | Airflow | - | 64 hex characters from which the Fernet key that encrypts connection passwords and variables is made. Generated; never change it, or saved secrets can't be read. |
| `AIRFLOW_ADMIN_PASSWORD` | Airflow | (secret) | Password of the first admin (12+ characters), set on the first boot only: change it in Airflow (Security > Users) afterwards. |
| `AIRFLOW_ADMIN_USERNAME` | Airflow | (secret) | Login of the first admin, created on the first boot only. |
| `AIRFLOW_ROLE` | Triggerer | triggerer | Which Airflow component this service runs; leave it at triggerer. |
| `DATABASE_URL` | Triggerer | - | Postgres URL, wired to the bundled Postgres; leave as is. |
| `DAGS_GIT_REPO` | Triggerer | - | Same as the Airflow service's; leave the reference. |
| `DAGS_GIT_TOKEN` | Triggerer | (secret) | Same as the Airflow service's; leave the reference. |
| `DAGS_GIT_BRANCH` | Triggerer | - | Same as the Airflow service's; leave the reference. |
| `DAGS_GIT_SUBDIR` | Triggerer | - | Same as the Airflow service's; leave the reference. |
| `AIRFLOW_API_HOST` | Triggerer | - | Private address of the Airflow service, where task workers reach the Execution API; leave as is. |
| `AIRFLOW_API_PORT` | Triggerer | - | Port of the Airflow service; leave as is. |
| `AIRFLOW_BASE_URL` | Triggerer | - | Same as the Airflow service's; leave the reference. |
| `AIRFLOW_JWT_SECRET` | Triggerer | (secret) | Same as the Airflow service's; leave the reference. |
| `AIRFLOW_SECRET_KEY` | Triggerer | (secret) | Same as the Airflow service's; leave the reference. |
| `AIRFLOW_EXAMPLE_DAG` | Triggerer | - | Same as the Airflow service's; leave the reference. |
| `AIRFLOW_FERNET_SEED` | Triggerer | - | Same as the Airflow service's; leave the reference. |
| `POSTGRES_DB` | Postgres | airflow | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `AIRFLOW_ROLE` | Scheduler | scheduler | Which Airflow component this service runs; leave it at scheduler. |
| `DATABASE_URL` | Scheduler | - | Postgres URL, wired to the bundled Postgres; leave as is. |
| `DAGS_GIT_REPO` | Scheduler | - | Same as the Airflow service's; leave the reference. |
| `DAGS_GIT_TOKEN` | Scheduler | (secret) | Same as the Airflow service's; leave the reference. |
| `DAGS_GIT_BRANCH` | Scheduler | - | Same as the Airflow service's; leave the reference. |
| `DAGS_GIT_SUBDIR` | Scheduler | - | Same as the Airflow service's; leave the reference. |
| `AIRFLOW_API_HOST` | Scheduler | - | Private address of the Airflow service, where task workers reach the Execution API; leave as is. |
| `AIRFLOW_API_PORT` | Scheduler | - | Port of the Airflow service; leave as is. |
| `AIRFLOW_BASE_URL` | Scheduler | - | Same as the Airflow service's; leave the reference. |
| `AIRFLOW_JWT_SECRET` | Scheduler | (secret) | Same as the Airflow service's; leave the reference. |
| `AIRFLOW_SECRET_KEY` | Scheduler | (secret) | Same as the Airflow service's; leave the reference. |
| `LOG_RETENTION_DAYS` | Scheduler | 30 | Task logs older than this many days are deleted from the volume (0 keeps them all). |
| `AIRFLOW_EXAMPLE_DAG` | Scheduler | - | Same as the Airflow service's; leave the reference. |
| `AIRFLOW_FERNET_SEED` | Scheduler | - | Same as the Airflow service's; leave the reference. |

## Configuration

- **Healthcheck:** `/api/v2/monitor/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`
- **Volume:** `/opt/airflow/logs`

**Category:** Automation · **Languages:** Shell, Python, Dockerfile

[View on Railway →](https://railway.com/deploy/airflow-server)
