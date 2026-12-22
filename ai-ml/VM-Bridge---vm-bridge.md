# Deploy VM Bridge on Railway

Run T3 Code and OpenCode agents on cloud VMs that sleep when idle.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/vm-bridge)

## About

VM Bridge runs your T3 Code and OpenCode agents on cloud VMs. Repositories share VMs, idle VMs sleep, and they wake when you send a message. One dashboard manages your VM providers, GitHub, agent sign-ins and devices. It's free and open source: you pay for this service and for the VMs while they run.

VM Bridge is one small, always-on server. It keeps T3 Code's connections open, starts VMs at your providers, puts idle ones to sleep and wakes them when a message arrives, so it needs to stay running and reachable from wherever you work. This template builds VM Bridge from its GitHub repository and runs it with a volume for its SQLite database, a generated dashboard password, a generated encryption key for the provider keys and sign-ins it saves, and an HTTPS address. Open that address, log in, add a provider and sign in an agent, then pair T3 Code with a link from the dashboard. The VMs themselves run at your providers, billed by them.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| VM Bridge | [vkpdeveloper/vmbridge](https://github.com/vkpdeveloper/vmbridge) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3774 | The port VM Bridge listens on. The service's domain forwards to it. |
| `VMBRIDGE_PASSWORD` | (secret) | Your first dashboard password, at least 8 characters. Generated for you; find it in this service's Variables tab. VM Bridge saves it on its first start, so change it later in the dashboard's Settings (changing this variable afterwards does nothing). |
| `VMBRIDGE_PUBLIC_URL` | - | The address VM Bridge puts in pairing links and answers the dashboard on: this service's Railway domain. If you add a custom domain, set this to it. |
| `VMBRIDGE_ENCRYPTION_KEY` | - | Encrypts the provider keys, GitHub token, agent sign-ins and environment variables VM Bridge saves. Generated for you. Keep a copy in a password manager: VM Bridge won't start with a different key, and without it the saved data can't be read. |

## Configuration

- **Healthcheck:** `/dashboard`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** TypeScript, CSS, Shell, HTML, JavaScript

[View on Railway →](https://railway.com/deploy/vm-bridge)
