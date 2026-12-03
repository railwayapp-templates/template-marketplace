# Deploy orca on Railway

Remote Orca server: an agent development environment you pair devices to

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/orca)

## About

[Orca](https://github.com/stablyai/orca) is an agent development environment: worktrees, terminals
and long-running coding-agent sessions in one workspace. This template deploys a **Remote Orca
Server** — Orca 1.4.287 running headless on Railway — so that workspace lives on a machine that
stays awake, and you pair your desktop, browser or phone to it.

Orca is an Electron desktop application, and upstream ships desktop packages rather than a container
image. This template installs the published Debian package, verified against a pinned digest, and
runs Linux's plain-Node `orcad` through the foreground `orca serve` CLI. No virtual display sits
between Tini and the CLI: normal stop reaches the daemon's graceful teardown and lock release.
The image supplies the packaged executable's missing shared library and runs as a non-root user.
A nonblocking kernel lock prevents two updated containers from owning the profile at once without
changing machine identity or deleting an upstream lock.

There is nothing to fill in before deploying. Orca mints a pairing identity on first boot and prints
the pairing URL to the deploy log, and a volume keeps that identity — along with your repositories,
agent accounts and configuration — across redeploys.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| orca | [RockinPaul/orca_railway_template](https://github.com/RockinPaul/orca_railway_template) | Web service |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/orca)
