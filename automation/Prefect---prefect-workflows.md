# Deploy Prefect on Railway

Python workflow orchestration: server, UI and a worker, with Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/prefect-workflows)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/prefect-workflows?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=prefect-workflows)

[Prefect](https://github.com/PrefectHQ/prefect) is a workflow orchestration framework for Python: turn functions into flows and tasks with a decorator, then schedule them, retry what fails, and watch every run and its logs in a web UI. This template runs the official Prefect 3.9.8 image as a server (API, UI and scheduler) behind a password, with its own Postgres and a worker that runs your deployed flows, plus an example deployment you can run in one click.

**Sign in.** Wait for the first deploy, open the Prefect service's domain and paste the whole value of `PREFECT_SERVER_API_AUTH_STRING` (`admin:` followed by a generated password) from the service's **Variables** tab into the login box. Every page of the UI and every API call needs it. To change it, set a new value in Railway: the worker picks it up too.

**Run the example.** Under **Deployments** open `hello/example`, then **Run > Quick run**. The worker starts it within a few seconds; the run's page shows each task and its logs. Delete the example whenever you like.

**Deploy your own flows.** On your computer, `pip install prefect`, then point the CLI at your server:

```
export PREFECT_API_URL=https://your-domain/api
export PREFECT_API_AUTH_STRING='admin:your-password'
```

The worker fetches your code from Git at every run, so deploy from a repository:

```python
from prefect import flow

flow.from_source(
    "https://github.com/you/your-repo.git",
    entrypoint="flows/etl.py:etl",
).deploy(name="etl", work_pool_name="railway", cron="0 * * * *")
```

`prefect deploy` with a `prefect.yaml` works the same way. For a private repository, add a GitHub credentials block or a token in the URL. Packages your flows import go in the worker's `EXTRA_PIP_PACKAGES` (space-separated), installed at each start.

**Without the worker.** A flow you run on your own machine with the two variables set reports to this server as well, so you can use Prefect only for its UI, logs and history and remove the worker service.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `postgres:18.7-alpine` | Database |
| Prefect | [two-workspaces/prefect-server](https://github.com/two-workspaces/prefect-server) | Web service |
| Prefect Worker | [two-workspaces/prefect-server](https://github.com/two-workspaces/prefect-server) | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | prefect | Database name; leave as is. |
| `DATABASE_URL` | Postgres | - | Connection URL on the private network; leave as is. |
| `POSTGRES_USER` | Postgres | (secret) | Database user; leave as is. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password. Set when the volume is empty; changing it here later doesn't change the database. |
| `PORT` | Prefect | 4200 | Port the server listens on; leave it at 4200. |
| `DATABASE_URL` | Prefect | - | Connection to the bundled Postgres; leave as is. |
| `PREFECT_ROLE` | Prefect | server | Runs the Prefect server (API and UI) in this service; leave as is. |
| `PREFECT_SERVER_API_AUTH_STRING` | Prefect | - | Your login: paste the whole value, admin:password, into the UI's login box. Also the CLI's PREFECT_API_AUTH_STRING. |
| `PORT` | Prefect Worker | 8080 | Port of the worker's health check; leave it at 8080. |
| `PREFECT_ROLE` | Prefect Worker | worker | Runs a process worker in this service; leave as is. |
| `PREFECT_UI_URL` | Prefect Worker | - | Address of the UI, used in links in the run logs. |
| `PREFECT_API_URL` | Prefect Worker | - | The server's API on the private network; leave as is. |
| `PREFECT_WORK_POOL` | Prefect Worker | railway | Work pool this worker takes runs from. Deploy your flows to it. |
| `EXTRA_PIP_PACKAGES` | Prefect Worker | - | Python packages your flows import, separated by spaces, e.g. pandas requests. Installed at every start. |
| `PREFECT_API_AUTH_STRING` | Prefect Worker | - | The server's login; leave as is. |

## Configuration

- **Start command:** `/bin/sh -c 'm=$(cat /sys/fs/cgroup/memory.max 2>/dev/null); case "$m" in ""|max) m=8000000000;; esac; sb=$((m / 1048576 / 8)); [ $sb -gt 128 ] && sb=128; [ $sb -lt 32 ] && sb=32; exec docker-entrypoint.sh postgres -c shared_buffers=${sb}MB -c max_wal_size=256MB'`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/health`

**Category:** Automation · **Languages:** Python, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/prefect-workflows)
