# Day 1 — P520 GPU media server
 
## Built
- Wiped a ThinkStation P520 (Xeon, RTX 3060 Ti) and installed Ubuntu Server
- NVIDIA driver + NVIDIA Container Toolkit (GPU inside Docker)
- Docker Compose stack: Jellyfin (NVENC hardware transcoding) + Tunarr (live TV channels)
- 1.8TB media drive, auto-mounts on boot
- Tailscale for remote access
- Reserved IP on the router, Wake-on-LAN, power-on after outage
- SSH keys, firewall (home network + Tailscale only), Cockpit, automatic security updates
- Reboot test passed: everything comes back up on its own
 
## Problems I hit
- Containers couldn't see the GPU ("failed to discover GPU vendor from CDI") → generated the CDI spec with nvidia-ctk
- Second hard drive failed its SMART health check (1,976 reallocated sectors) → retired it
- Wake-on-LAN kept resetting to off every boot → made a systemd service to turn it on at startup
 
## Next
- Control tower (dashboard + uptime monitoring)
- Fix P520 #2's power supply → photo server
