# Deploy AgentRun on Railway

AgentRun, an open-source platform for running agents, on Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/agentrun-2)

## About

AgentRun is an open-source platform that runs your agents with self-improvement, durable execution and a control plane
on top of the agent harness you already use (Claude Agent, Codex, pi, OpenCode). This template deploys AgentRun Server,
its API, its console and a runner, as one service.

The template runs the published `ghcr.io/parcha-ai/agentrun-server` image as one service with a volume at `/data`. The
volume keeps the store, the agents' files and the coding harnesses the server installs on first use. Railway's health
check reads `/v2/health`. Each deploy makes its own API token (`AGENTRUN_TOKEN`) and seal key (`AGENTRUN_SEAL_KEY`), and
sets `AGENTRUN_PUBLIC_URL` to the service's Railway domain.

Open that domain once the deploy is active. The first visit asks for a setup code, so paste the value of
`AGENTRUN_TOKEN` from the service's Variables tab and set your password. Then Continue with ChatGPT or add a model key in
the console. You don't need a model key to deploy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| AgentRun | `ghcr.io/parcha-ai/agentrun-server:beta` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `AGENTRUN_TOKEN` | (secret) |
| `AGENTRUN_RUN_USER` | (secret) |

## Configuration

- **Start command:** `/bin/sh -c "chown 1000:1000 /data && chmod 711 /data &&{ [ ! -d /data/lost+found ] || chown -h 1000:1000 /data/lost+found; } && exec setpriv --reuid=1000 --regid=1000 --init-groups env HOME=/home/node /opt/agentrun/packages/serve/launcher/agentrun-serve -- /usr/bin/tini -- /bin/sh /opt/agentrun/packages/serve/docker/start.sh server-and-runner --data /data --listen 0.0.0.0 --port 7340 --drain-timeout 6s"`
- **Healthcheck:** `/v2/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/agentrun-2)
