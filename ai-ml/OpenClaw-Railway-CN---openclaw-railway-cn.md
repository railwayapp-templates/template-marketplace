# Deploy OpenClaw Railway CN on Railway

Deploy OpenClaw on Railway with a secure setup wizard and persistent state.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openclaw-railway-cn)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openclaw-railway-cn?utm_medium=integration&utm_source=template&utm_campaign=generic)

在 Railway 上一键部署 OpenClaw，自带浏览器初始化页面、Control UI、可选 Web TUI
和持久化数据卷。模板源码来自
[`wsbjj/openclaw-railway-template`](https://github.com/wsbjj/openclaw-railway-template)。
当前模板使用增强版 `feat-feishu` 分支的模型配置和初始化界面。

模板构建一个 OpenClaw wrapper 容器：`/setup` 提供受密码保护的初始化向导，完成后生成本地
Gateway 配置并启动 OpenClaw。`/` 提供 Control UI，`/tui` 在启用后提供浏览器终端。

Railway Volume 挂载在 `/data`，用于保存 OpenClaw 配置、凭据、会话、工作区和运行时缓存。
容器通过 Railway 注入的环境变量和持久化卷运行，不需要单独维护虚拟机、反向代理或 TLS。

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| OpenClaw | [wsbjj/openclaw-railway-template](https://github.com/wsbjj/openclaw-railway-template) (branch: feat-feishu) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port used by the wrapper web server. |
| `ENABLE_WEB_TUI` | false | Set to true to enable the optional browser terminal. |
| `SETUP_PASSWORD` | (secret) | Password that protects the setup wizard and encrypted exports. |
| `OPENCLAW_VERSION` | - | Optional npm version tag for OpenClaw; leave blank for the bundled default. |
| `OPENCLAW_STATE_DIR` | /data/.openclaw | Persistent directory for OpenClaw configuration and credentials. |
| `INTERNAL_GATEWAY_HOST` | 127.0.0.1 | Internal OpenClaw Gateway host used by the wrapper. |
| `INTERNAL_GATEWAY_PORT` | 18789 | Internal OpenClaw Gateway port used by the wrapper. |
| `OPENCLAW_GATEWAY_TOKEN` | (secret) | Token used to authenticate with the OpenClaw Gateway. |
| `OPENCLAW_WORKSPACE_DIR` | /data/workspace | Persistent directory for the OpenClaw agent workspace. |

## Configuration

- **Healthcheck:** `/setup/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** HTML, JavaScript, CSS, Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/openclaw-railway-cn)
