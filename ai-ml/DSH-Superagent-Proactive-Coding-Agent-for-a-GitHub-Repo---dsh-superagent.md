# Deploy DSH Superagent | Proactive Coding Agent for a GitHub Repo on Railway

Mention an agent on a GitHub issue, get a pull request back. Self-hosted.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/dsh-superagent)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/dsh-superagent?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=dsh-superagent)

[DSH Superagent](https://github.com/deepseek-ai/dsh-superagent-prototype) is a proactive coding agent for one GitHub repository, built on [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness). Mention its account on an issue, and it opens a ticket, works in its own session and checkout, and answers in the same conversation, usually with a pull request. A web panel shows what needs a person. This template runs it always-on behind a password, with its state on a volume.

This is a community template, not made or supported by DeepSeek. DeepSeek publishes Superagent as a **research prototype for reference, not an official product or production-ready software**, on a preview release of DeepSeek Harness. Try it on a repository you can afford to experiment on.

One service, one volume at `/data`:

- DeepSeek Harness and the Superagent bundle, both pinned, listening only inside the container
- Caddy on the public port, with a password in front of the panel, since DeepSeek Harness has no login of its own
- `git`, `gh`, Node 22, Python 3 and build tools, so the agent can run your repo's builds and tests

The volume holds the agent's database, sessions, a clone of your repository and one checkout per ticket.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| dsh-superagent | [two-workspaces/dsh-superagent](https://github.com/two-workspaces/dsh-superagent) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port of the panel. Do not change. |
| `WEB_USER` | (secret) | Username for the panel login. |
| `WEB_PASSWORD` | (secret) | Password for the panel login. The panel controls an agent with full access to this container, so keep it strong. |
| `DEEPSEEK_API_KEY` | (secret) | Optional. DeepSeek API key (platform.deepseek.com). Or add any provider later in the panel under Settings > Models. |
| `GITHUB_REPOSITORY` | - | The one repository the agent works on, as owner/name. The agent account needs write access to it. |
| `AGENT_GITHUB_TOKEN` | (secret) | Classic GitHub token of the agent's own dedicated account, with the repo, read:org, notifications and workflow scopes. Not your personal account: everything the agent writes appears under this name. |
| `GITHUB_ALLOWED_LOGINS` | (secret) | GitHub logins that may ask the agent for work, separated by commas. Start with just yours. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** Shell, Python, Dockerfile

[View on Railway →](https://railway.com/deploy/dsh-superagent)
