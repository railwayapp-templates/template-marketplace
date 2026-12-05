# Deploy Terminal on Railway

Browser shell inside your Railway project's private network.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/terminal)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/terminal?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=terminal)

[Terminal](https://github.com/two-workspaces/project-shell) is a browser shell that runs inside your Railway project's private network. Add it to a project that already has Postgres, MySQL, Redis or MongoDB, open its domain, and you have `psql`, `mysql`, `redis-cli`, `mongosh`, the dump tools and the Railway CLI right next to your data. Nothing gets a public TCP proxy, and traffic over the private network doesn't count as egress.

One service and a small volume for your home directory. A `ttyd` web terminal behind basic auth drops you into a `tmux` session, so a long `pg_dump` or migration keeps running when you close the tab. The `db` command finds the databases in the project and opens the right client:

```
$ db
   1  postgres Postgres/DATABASE_URL  postgresql://postgres:•••@postgres.railway.internal:5432/railway
   2  redis    Redis/REDIS_URL        redis://default:•••@redis.railway.internal:6379

$ db 1            # psql on Postgres
$ db dump 1       # pg_dump -Fc into ~/dumps
```

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| terminal | `ghcr.io/two-workspaces/project-shell:ed89758` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 7681 | Port of the browser terminal. Do not change. |
| `WEB_USER` | (secret) | Username for the browser terminal login. |
| `WEB_PASSWORD` | (secret) | Password for the browser terminal login. The shell can reach every database in the project, so keep it strong. |

## Configuration

- **Healthcheck:** `/healthcheck`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/root`

**Category:** Other

[View on Railway →](https://railway.com/deploy/terminal)
