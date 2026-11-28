# Deploy Tailscale on Railway

Exit node and subnet router for your tailnet, with your Railway services

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/tailscale-vpn)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/tailscale-vpn?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=tailscale-vpn)

Tailscale is a mesh VPN built on WireGuard: your devices join one private network, a tailnet, wherever they are. This template adds a Railway machine to your tailnet. It does two jobs: an exit node, so your phone or laptop can browse from Railway's IP in the region you choose, and a subnet router, so your devices can reach this project's private services, such as a database, by their `railway.internal` names without exposing them to the internet.

This is a community template, not made or supported by Tailscale.

Tailscale's official image runs on Railway, but not cleanly. Railway containers have no TUN device, so it has to run Tailscale's userspace network stack. Without an auth key, `tailscale up` waits for a login, and the container gives up after 60 seconds and crash-loops. A single-use key fails on every restart after the first. And a node without a volume becomes a new machine on each redeploy.

This template handles those. It runs in userspace mode, keeps the node's identity on a volume, logs in only once, and waits as long as you need for a login.

**Log in:** deploy, open the service's **Deploy Logs**, and open the line `Log in to add this node to your tailnet: https://login.tailscale.com/a/...`. It repeats until you use it. Or put an auth key from the admin console (Settings > Keys) in `TS_AUTHKEY` before deploying.

**Use it as an exit node:** in the [admin console](https://login.tailscale.com/admin/machines), open the machine's menu, choose **Edit route settings**, and tick **Use as exit node**. Then pick it as the exit node on any device. Traffic leaves from the region set in the service's **Settings > Regions**.

**Reach your Railway services:** in the same **Edit route settings**, approve the two subnet routes (an IPv4 `10.x.0.0/9` range and `fd12::/16`). For names, go to **DNS > Add nameserver > Custom**, enter `fd12::10`, turn on **Restrict to domain**, and enter `railway.internal`. Then, from any device on your tailnet, `postgres.railway.internal:5432` works the way it does inside Railway.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Tailscale | `ghcr.io/two-workspaces/tailscale:98b463e` | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TS_ROUTES` | - | More subnet routes to advertise, comma-separated |
| `TS_AUTHKEY` | - | Auth key from the Tailscale admin console (Settings > Keys). Leave empty to log in with the link in the deploy logs |
| `TS_HOSTNAME` | railway | Machine name in your tailnet |
| `TS_EXIT_NODE` | true | Offer this node as an exit node, so your devices can browse from Railway's IP |
| `TS_EXTRA_ARGS` | - | Extra flags for the first 'tailscale up', such as --advertise-tags=tag:railway |
| `TS_LOGIN_SERVER` | (secret) | Control server URL, for Headscale. Empty uses Tailscale's |
| `TS_RAILWAY_ROUTES` | true | Offer this project's private network as subnet routes, to reach other services from your tailnet |

## Configuration

- **Volume:** `/var/lib/tailscale`

**Category:** Other

[View on Railway →](https://railway.com/deploy/tailscale-vpn)
