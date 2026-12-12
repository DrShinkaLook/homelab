# Day 3: V.I.S.I.O.N, monitoring + dashboard

## Built
- `apps` container on Proxmox (Debian 13 LXC + Docker), snapshot before changes
- **Uptime Kuma**: 8 monitors (servers, Jellyfin, Tunarr, Proxmox, Minecraft) + a public-style status page
- **Glances** on the P520 feeding live CPU, RAM, GPU, temps, disk, network and top processes
- **Homepage** dashboard "V.I.S.I.O.N" (Virtual Infrastructure & Storage Operations Node):
  - tabs: Command Center · Grafana · Media Center · Network Layout
  - rack-style groups (U1 · p520, U2 · tower), fastfetch-style system card, icon launcher
  - Catppuccin Mocha theme, self-hosted IBM Plex Mono + Departure Mono fonts (no outside calls)
- **Prometheus + Grafana** with node_exporter (P520 + Tower) and nvidia_gpu_exporter: 15 days of history, Node Exporter Full + NVIDIA GPU Metrics dashboards
- Read-only **Proxmox API token** (PVEAuditor) for the dashboard

## Problems I hit
- Glances' default image is Alpine-based, so the NVIDIA libraries (built for glibc) couldn't load and the GPU showed empty → switched to the Ubuntu-based Glances image
- Homepage's Glances widget didn't understand the Glances 5 API (`p.find is not a function`) → pinned Glances 4
- Proxmox widget showed 0/0 and NaN → a privilege-separated API token only gets permissions its user also has; gave the user PVEAuditor too
- Editing a container's network file from inside gets overwritten by Proxmox on reboot → changes go through `pct set` on the host

## What I learned
- Exporters collect, Prometheus stores, Grafana draws
- Pin versions: "latest" can change the API under you
- Least privilege: the dashboard can read everything and change nothing

## Next
- Backups: TrueNAS Vault on the P510 (3-2-1)
- Private encrypted storage server (R330)
- Portfolio site behind a Cloudflare Tunnel
