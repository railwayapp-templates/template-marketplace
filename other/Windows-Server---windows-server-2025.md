# Deploy Windows Server on Railway

Windows Server 2025 with IIS on your domain, plus SSH and RDP. Needs Pro.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/windows-server-2025)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/windows-server-2025?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=windows-server)

This template runs Windows Server 2025 on Railway as a server you host things on. IIS serves your website on your Railway domain. You manage the server over SSH (PowerShell), Remote Desktop, or a web console in your browser. On first boot it downloads the installer from Microsoft, installs Windows unattended and sets up IIS and OpenSSH, with nothing to click through. It needs a Railway Pro plan (see below).

Windows runs in a QEMU virtual machine, packaged by the open source [dockur/windows](https://github.com/dockur/windows) project. Railway offers no hardware virtualization (KVM), so QEMU emulates the CPU. It's several times slower than a Windows VPS, which suits a small IIS site, an internal tool, a Windows-only service or a scheduled job. It doesn't suit heavy traffic.

The service gets two public addresses:

- **Your site:** a Railway domain on port 80, served by IIS. Add your own domain to it in *Settings → Networking*, and Railway serves it over HTTPS.
- **The web console:** a second Railway domain showing the Windows screen in your browser, behind the Windows login.

SSH (port 22) and Remote Desktop (port 3389) each get a TCP proxy. All of them use the Windows account in `USERNAME` and `PASSWORD`. The virtual disk lives on the volume at `/storage`, so your sites, settings and files survive redeploys.

Want a Windows desktop to use rather than a server? See the [Windows](https://railway.com/deploy/windows?referralCode=sLjDXb) template by the same author.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| windows-server | `ghcr.io/two-workspaces/windows:4b3529d` | TCP service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8006 | Port of the web console (the Windows screen in your browser). Do not change. |
| `VERSION` | 2025 | Which Windows Server to install on first boot: 2025 (default), 2022 or 2019. Evaluation editions downloaded from Microsoft. |
| `PASSWORD` | (secret) | Windows administrator password, for RDP, SSH and the web console. Keep it strong: SSH and RDP are open to the internet. |
| `RAM_SIZE` | 4G | Memory for Windows. The service needs this plus 2 GB. |
| `USERNAME` | (secret) | Windows administrator name, for RDP, SSH and the web console. |
| `CPU_CORES` | 4 | Virtual CPU cores for Windows. |
| `USER_PORTS` | 80,22 | Ports passed through to Windows: 80 for IIS, 22 for SSH. Add a port here to reach another service inside Windows. |
| `SERVER_ROLES` | ssh,iis | Set up on first install, in this order: ssh (OpenSSH, PowerShell shell) and iis (web server on your Railway site domain). Comma-separated; empty for neither. |

## Configuration

- **Healthcheck:** `/healthcheck`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 22, 3389
- **Volume:** `/storage`

**Category:** Other

[View on Railway →](https://railway.com/deploy/windows-server-2025)
