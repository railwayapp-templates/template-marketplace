# Deploy DeepSeek Harness | Coding Agent Web UI with Password Login on Railway

DeepSeek's coding agent in your browser, behind a login, with saved work.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deepseek-harness)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/deepseek-harness?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=deepseek-harness)

[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) is DeepSeek's open-source coding agent. It reads and edits code, runs commands and works through tasks with you from a browser. This template runs its web UI as a Railway service behind a password, with sessions and repos kept on a volume.

This is a community template, not made or supported by DeepSeek.

The web UI refuses to listen on anything but loopback and logs in with a one-time token printed to the console, which doesn't suit a server. This template puts Caddy in front on Railway's public port. You sign in with `WEB_USER` and `WEB_PASSWORD`, and the proxy passes DSH's token on for you, so you never handle it and it never reaches the deploy logs.

Settings is usually disabled on any address other than localhost. The image patches that one check so the Models page works from your Railway domain, and the build fails if a new DSH version changes that code.

After deploying, open the service's domain and sign in. Set `DEEPSEEK_API_KEY`, or save a key under Settings > Models from the account menu at the bottom left. Then choose **Add workspace**, pick the `workspace` folder, and start a session. Without a key the UI opens but the agent can't answer. Model usage is billed by your provider, not by this template.

**The agent has full shell access to this container.** Anyone who has the password can run commands in it and read its variables, including `GH_TOKEN` and your API key. Use a long password and a token limited to the repos the agent should touch.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| DeepSeek Harness | [two-workspaces/deepseek-harness](https://github.com/two-workspaces/deepseek-harness) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port the login proxy listens on. |
| `GH_TOKEN` | (secret) | GitHub token, for private repos and for pushing. The agent can read it, so use a fine-grained token limited to the repos it should touch. |
| `WEB_USER` | (secret) | Username for the login page. |
| `WEB_PASSWORD` | (secret) | Password for the login page. The agent can run any command in this container, so keep it long. |
| `DEEPSEEK_API_KEY` | (secret) | Your DeepSeek API key, from platform.deepseek.com. Leave empty to save it, or another provider's, in Settings > Models instead. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** Shell, Dockerfile, Python

[View on Railway →](https://railway.com/deploy/deepseek-harness)
