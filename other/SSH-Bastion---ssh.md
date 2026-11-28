# Deploy SSH Bastion on Railway

Key-only SSH jump host: tunnel to private Postgres, Redis and services.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ssh)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ssh?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=ssh)

SSH Bastion is a small, key-only OpenSSH jump host that runs inside your Railway project. It lets you reach the project's private services from your own machine: open a tunnel to `postgres.railway.internal:5432`, then point `psql`, TablePlus or your local app at `localhost`. Your database never needs a public TCP proxy.

Railway services talk to each other over a private network (`‹service›.railway.internal`) that the internet can't reach. That's what you want for databases, but it also locks you out when you need to inspect data, run a migration from your laptop or debug an internal API. The usual workaround, a public TCP proxy on the database, exposes it to anyone who finds the port and guesses or leaks the password.

This template adds one tiny service with a TCP proxy on port 22. It's Alpine with OpenSSH, it uses about 3 MB of memory, and it has no web interface. Login is by public key only, as a regular user. Its host keys live on a volume, so the fingerprint stays the same across redeploys.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| ssh-bastion | `ghcr.io/two-workspaces/ssh:afe7530` | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `SSH_USER` | (secret) | User name to log in as. Not root. |
| `AUTHORIZED_KEYS` | - | Who can log in: your public key (cat ~/.ssh/id_ed25519.pub), one per line, or github:<username> to use the keys on that GitHub account. |

## Configuration

- **TCP Proxies:** 22
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/ssh)
