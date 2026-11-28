# Deploy Windows Desktop on Railway

Run Windows Server, 11 or 10 in a browser tab or over Remote Desktop.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/windows-desktop)

## About

![Windows logo](https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/microsoft-windows.svg)

This template runs a **full Windows desktop in a virtual machine** on Railway and streams it to your browser, with Remote Desktop (RDP) access as well. Choose Windows Server 2022, 2025 or 2019, Windows 11 or 10, or the LTSC editions. On first boot it downloads the official installer from Microsoft and installs Windows unattended, then you sign in from any device and get a normal desktop with Edge, PowerShell and anything you install, kept on a persistent volume. It is built on dockur/windows, an MIT-licensed project with about 54,000 GitHub stars that packages Windows in QEMU; this template uses its v6.06 release. Railway has no hardware virtualization, so the CPU is emulated and Windows runs several times slower than on a real PC. **It needs a Railway Pro plan** for the memory and disk Windows requires. Windows 365 Business cloud PCs start at about $29–36 per user per month.

---

Many people only need Windows now and then: a Windows-only tool, a quick test in Edge, an old business app, or a scheduled script. Buying a PC or a Windows cloud subscription for that is overkill. This template gives you a disposable or long-lived Windows machine that you control, reachable from a Mac, Linux machine, Chromebook or tablet.

**Desktop in the browser.** Open your Railway domain, sign in, and use Windows in a browser tab with no client to install.

**Remote Desktop.** Connect any RDP client, such as Microsoft's Windows App, through the TCP proxy. RDP feels faster than the browser view and supports clipboard sharing.

**Choice of versions.** Windows Server 2022 (default), 2025 or 2019, Windows 11 or 10, and the 11 and 10 LTSC editions.

**Unattended install.** The installer is downloaded straight from Microsoft and Windows sets itself up with your username and password, with no setup screens to click through.

**Persistent disk.** The virtual disk lives on the volume and only grows as Windows writes data, so your apps and files stay between restarts.

**Protected access.** Both the web viewer and RDP require the Windows account from `USERNAME` and `PASSWORD`, with a strong password generated for you.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| windows | `ghcr.io/two-workspaces/windows:9e7807a` | TCP service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8006 | Port of the browser-based Windows viewer; the Railway domain points here. Leave it at 8006. |
| `VERSION` | 2022 | Windows edition set up on first boot. 2022 Server by default; 11, 10, 2025 and 2019 also work. |
| `PASSWORD` | (secret) | Generated password for the Windows account and the browser login. |
| `RAM_SIZE` | 4G | Memory given to the Windows VM. Leave about 2 GB more on the service plan. |
| `USERNAME` | (secret) | Name of the Windows account, also used for the browser login. |
| `CPU_CORES` | 4 | Number of virtual CPU cores the Windows VM gets. |

## Configuration

- **Healthcheck:** `/healthcheck`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 3389
- **Volume:** `/storage`

**Category:** Other

[View on Railway →](https://railway.com/deploy/windows-desktop)
