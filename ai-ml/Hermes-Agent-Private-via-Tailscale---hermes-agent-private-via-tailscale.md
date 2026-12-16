# Deploy Hermes Agent (Private via Tailscale) on Railway

Private Hermes Agent over Tailscale. No public URL, zero config.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/hermes-agent-private-via-tailscale)

## About

[Hermes Agent](https://github.com/NousResearch/hermes-agent) is the open-source, self-improving AI agent from Nous Research, with persistent memory, skills, a terminal, web search and scheduled (cron) jobs. This template runs your own Hermes on Railway, reachable **only from your Tailscale tailnet**, from **Hermes Desktop** or a browser. No public URL.

The template deploys two services:

- **hermes**: the official `nousresearch/hermes-agent` image, with its data on a volume (backed up daily).
- **tailscale**: a Tailscale machine that serves `https://hermes.<your-tailnet>.ts.net` and forwards to Hermes over Railway's private network.

### Setup

**1. Deploy.** There are no variables to fill in. The first build takes 3–5 minutes.

**2. Add the machine to your Tailscale account.** Open the **tailscale** service → **Deployments → View logs**, open the `https://login.tailscale.com/a/...` link and sign in. The link is valid for 30 minutes; **Redeploy** for a new one.

**3. Enable HTTPS** (once per tailnet). Open the [DNS page](https://login.tailscale.com/admin/dns) of the Tailscale admin console, check that **MagicDNS** is on, then under **HTTPS Certificates** click **Enable HTTPS**. Without this, Hermes is not reachable.

**4. Get your Hermes URL**, `https://hermes.<tailnet>.ts.net`, from either place:

- **Tailscale**: on the [Machines page](https://login.tailscale.com/admin/machines), open the `hermes` machine, copy its full domain name and put `https://` in front.
- **Railway logs**: copy it from the tailscale logs, under `Hermes is ready on your tailnet`. If that message doesn't appear, **Restart** the tailscale service.

**5. Connect** from a device on your tailnet:

- **Hermes Desktop**: **Settings → Machines → Add connection → Remote machine**, paste your Hermes URL, then **Session token** (`HERMES_DASHBOARD_SESSION_TOKEN`) or **Sign in** (`admin` and `HERMES_DASHBOARD_BASIC_AUTH_PASSWORD`). Both values are in the **hermes** service's Variables tab.
- **Browser**: open your Hermes URL and sign in with the same username and password.

The first request can take up to a minute while the certificate is issued. Then pick your model in Hermes.

**6. Disable key expiry** (recommended). On the [Machines page](https://login.tailscale.com/admin/machines), open the `hermes` machine's menu and choose **Disable key expiry**. Otherwise Tailscale asks you to sign it in again after 180 days.

### Reach your other devices (optional)

Off by default. Set `TAILNET_ACCESS=on` on the **tailscale** service and redeploy both services to let Hermes connect to other machines on your tailnet. Tailscale's default rules allow **every** device, so [limit them first](https://github.com/lludol/hermes-agent-tailscale-railway#reach-your-other-devices-optional).

### Troubleshooting

- **`127.0.0.1:443: connection refused`** (tailscale logs): HTTPS is not being served. Do step 3, then **Restart** the tailscale service.
- **`127.0.0.1:80: connection refused`**: something opened `http://`. Use `https://`.
- **`[RATELIMIT]`**: Tailscale is only muting repeated log lines. Nothing to fix.
- **`502 Bad Gateway`**: Hermes is still starting. Wait for the **hermes** service to turn green.
- **Machine named `hermes-1`**: delete the old `hermes` machine in Tailscale and rename the new one.

More in the [README](https://github.com/lludol/hermes-agent-tailscale-railway#readme).

### Known limitation

Hermes' built-in browser doesn't work on Railway for now. Web search and page reading still work. For browsing, add a [Browser Use](https://browser-use.com) or [Browserbase](https://www.browserbase.com) key in Hermes.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| hermes | [lludol/hermes-agent-tailscale-railway](https://github.com/lludol/hermes-agent-tailscale-railway) (root: /hermes) | Database |
| tailscale | [lludol/hermes-agent-tailscale-railway](https://github.com/lludol/hermes-agent-tailscale-railway) (root: /tailscale) | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | hermes | 9120 | Port the Hermes Webapp listens on. Also used by the Railway healthcheck. |
| `TAILNET_ACCESS` | hermes | - |  Follows TAILNET_ACCESS on the tailscale service. Do not edit; change it there. |
| `TAILNET_PROXY_HOST` | hermes | - | Private hostname of the tailscale service, used for outbound tailnet access. Do not edit. |
| `HERMES_DASHBOARD_SESSION_TOKEN` | hermes | (secret) | Token for Hermes Desktop's "Session token" connection option. |
| `HERMES_DASHBOARD_BASIC_AUTH_SECRET` | hermes | (secret) | Key that signs login sessions, keeping you signed in across restarts. |
| `HERMES_DASHBOARD_BASIC_AUTH_PASSWORD` | hermes | (secret) | Password to sign in from the browser or Hermes Desktop ("Sign in"). |
| `HERMES_DASHBOARD_BASIC_AUTH_USERNAME` | hermes | (secret) | Username to sign in from the browser or Hermes Desktop ("Sign in"). |
| `PORT` | tailscale | 9002 | Port of the Tailscale health endpoint (/healthz) used by the Railway healthcheck. |
| `HERMES_PORT` | tailscale | - | Port of the Hermes Webapp that Tailscale forwards traffic to. |
| `TS_HOSTNAME` | tailscale | hermes | Tailscale machine name. Your URL is https://<TS_HOSTNAME>.<tailnet>.ts.net. |
| `TAILNET_ACCESS` | tailscale | off | "on" lets Hermes reach your other Tailscale machines, as far as your access rules allow. Redeploy both services after changing it. |
| `HERMES_PRIVATE_HOST` | tailscale | - | Private address of the hermes service. Set automatically, don't change. |

## Configuration

- **Healthcheck:** `/api/status`
- **Volume:** `/opt/data`
- **Healthcheck:** `/healthz`
- **Volume:** `/var/lib/tailscale`

**Category:** AI/ML · **Languages:** Shell, TypeScript, Dockerfile

[View on Railway →](https://railway.com/deploy/hermes-agent-private-via-tailscale)
