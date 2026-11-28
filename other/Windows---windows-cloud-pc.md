# Deploy Windows on Railway

A personal Windows PC in the cloud for apps your Mac or Linux cannot run.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/windows-cloud-pc)

## About

![Windows logo](https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/microsoft-windows.svg)

Sooner or later most Mac, Linux and Chromebook users hit a program that only runs on Windows: a tax tool, a bank's signing utility, a hardware configurator, an old business app or an Office macro. This template gives you a **personal Windows PC in the cloud** for exactly those moments. It installs Windows in a virtual machine on Railway, then you open it in a browser tab or connect with any Remote Desktop app. Your programs and files stay on a persistent volume between sessions. It is built on dockur/windows, an MIT-licensed project with about 54,200 GitHub stars that runs Windows in QEMU, and uses its v6.06 release. Railway has no hardware virtualization, so Windows runs under CPU emulation: slower than a real PC, but fine for occasional apps and light work. **A Railway Pro plan is required** for the memory and disk Windows needs. Windows 365 cloud PCs cost roughly $30 or more per user per month (approximate).

---

A cloud PC is useful when you need Windows only sometimes and do not want a second computer, dual boot or a local virtual machine eating your laptop's memory.

**Works from any device.** Use Windows from macOS, Linux, ChromeOS, an iPad or a borrowed computer, in a browser tab with nothing to install.

**Remote Desktop for daily use.** Connect Microsoft's Windows App, Remmina or any RDP client for a smoother picture, clipboard sharing and full-screen mode.

**Install once, use whenever.** Programs you install stay on the volume, so the next session starts where you left off.

**Your choice of Windows.** Install Windows 11 or 10 for desktop apps, an LTSC edition for a lean system, or Windows Server 2022, 2025 or 2019.

**Hands-free setup.** The installer comes straight from Microsoft and Windows configures itself with your username and password.

**Keeps your laptop clean.** Odd installers, drivers and trial software stay in the cloud PC, not on your own machine.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| windows | `ghcr.io/two-workspaces/windows:db5faba` | TCP service |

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

[View on Railway →](https://railway.com/deploy/windows-cloud-pc)
