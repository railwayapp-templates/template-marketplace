# Deploy Microsoft Windows on Railway

Windows 11 desktop in the browser or over RDP, kept on a volume. Needs Pro.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/windows)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/windows?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=windows)

This template runs a [Windows desktop](https://github.com/dockur/windows) on Railway and streams it to your browser. It needs a Railway Pro plan (see below). By default it's Windows 11 Pro. On first boot it downloads the installer from Microsoft and installs Windows unattended. After that you log in from any device and get a normal Windows 11 desktop with Edge, PowerShell and everything you install, kept on a volume.

Windows runs in a QEMU virtual machine, packaged by the open source [dockur/windows](https://github.com/dockur/windows) project. Railway offers no hardware virtualization (KVM), so QEMU emulates the CPU. It works, but it's several times slower than a Windows VPS: fine for running a Windows-only tool, testing a site in Edge, or a scheduled job, and not for gaming or heavy apps.

The browser desktop and Remote Desktop are both protected by the Windows account in `USERNAME` and `PASSWORD`. The virtual disk lives on the volume at `/storage`, so installed software and files survive redeploys.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| windows | `ghcr.io/two-workspaces/windows:4b3529d` | TCP service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8006 | Port of the browser desktop. Do not change. |
| `VERSION` | 11 | Which Windows to install on first boot: 11 (Windows 11 Pro, default), 10 (Windows 10 Pro), 11l or 10l (LTSC), or 2025, 2022 or 2019 (Windows Server). Downloaded from Microsoft; activate with your own key. |
| `PASSWORD` | (secret) | Windows account and browser login password. Keep it strong: it gates a full Windows machine. |
| `RAM_SIZE` | 4G | Memory for Windows. The service needs this plus 2 GB. |
| `USERNAME` | (secret) | Windows account and browser login name. |
| `CPU_CORES` | 4 | Virtual CPU cores for Windows. |

## Configuration

- **Healthcheck:** `/healthcheck`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 3389
- **Volume:** `/storage`

**Category:** Other

[View on Railway →](https://railway.com/deploy/windows)
