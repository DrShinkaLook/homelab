# 🖥️ Kobi's Homelab

I had a closet full of servers and workstations collecting dust, parents who needed somewhere to store their stuff, and a winter break I didn't want to spend doomscrolling. So I drilled through the attic framing, ran Ethernet down the wall into my room, and started building.

This isn't my first homelab. My old setup peaked at 18 devices, but it got cluttered and I never documented any of it, so I wiped everything and started over. I've done most of this before. This time I'm doing it cleaner, doing it better, and writing it all down.

I'm using it to sharpen my Linux skills, stop paying for streaming, and put good hardware back to work. The long-term goal is to build my own mini datacenter, and maybe one day own a real one.

## 🧭 What I'm Doing Differently

Last time I tried to set up everything at once, and it turned into a mess. This time I'm going one device at a time:

1. Set up one machine and give it a clear job
2. Test it and make sure it works
3. Write it down
4. Move on to the next one

It's slower, but it's way more organized.

## 📸 The Setup

![The setup](setup.jpg)
*OptiPlexes stacked up, the laptop I run everything from, and the switch*

![The servers](servers.jpg)
*The ThinkStation lineup*

### 🔌 The Rewire

![Rewired machines](wiring.jpg)
*I rewired the whole homelab so cables are easier to trace and swap. Still cleaning up the floor.*

![Oracle micro PC](micro.jpg)
*One of the Oracle micro PCs*

![Drives and enclosures](drives.jpg)
*Took the drives out of the OWC enclosures and laid them out with my other spares*

### 📦 Extras + Spare Parts

![Spare parts](spares.jpg)
*Cases, cables, and parts I've collected over time, some from Facebook Marketplace and some given to me for free*

### The rewire

I rewired the whole lab so every cable is easier to trace, reach, and swap.

![Rewired OptiPlexes and ThinkStation running to the switch](wiring.jpg)
*Two OptiPlexes and a ThinkStation, all wired back to the switch*

![Oracle MICROS mini PC](oracle-micro.jpg)
*One of the Oracle micro PCs*

![Hard drives next to the open OWC enclosures](drives.jpg)
*Drives pulled from the retired OWC enclosures, plus some spares*

### The parts pile

![Spare cases, cables, and parts](spare-parts.jpg)
*Extra parts I've collected over the years, from Facebook Marketplace finds to stuff people gave me for free*

## 🧰 Hardware

### Servers
| Device | Qty | Role |
|---|:-:|---|
| Lenovo ThinkStation P520 (Xeon, RTX 3060 Ti) | 1 | GPU + media server |
| Lenovo ThinkStation P520 | 1 | Cameras (PSU fix pending) |
| Lenovo ThinkStation P510 | 2 | Photo server (Immich) + backups |
| Dell PowerEdge R330 | 1 | Storage server |
| Dell PowerEdge R630 | 1 | Proxmox VM lab |

### Small Nodes
| Device | Qty | Role |
|---|:-:|---|
| Dell OptiPlex 5050 (i5) | 2 | Game server / Home Assistant + sync |
| Beelink Mini S | 1 | Dashboard + monitoring |
| Oracle micro PC | 5 | TV box, dashboard screen, learning cluster |
| Raspberry Pi 3 | 1 | Network-wide ad blocking |

### Storage & Network
| Device | Qty | Role |
|---|:-:|---|
| OWC Mercury Elite Pro Dual | 2 | Retired (not detected over USB) |
| 24-port Ethernet switch | 2 | Network backbone + spare |

### Workstations & Extras
| Device | Qty | Role |
|---|:-:|---|
| Gaming PC | 1 | Daily driver |
| Laptop | 1 | Control station |
| Monitors | — | Consoles + dashboard display |
| Amazon Echo Dot (3rd Gen) | 1 | Smart home voice (moving to local voice control) |

## ✅ Running Now

- **Ubuntu Server** on the P520
- **Proxmox VE** hypervisor on the Tower (OptiPlex)
- **V.I.S.I.O.N** dashboard (Homepage) with live stats from Glances
- **Prometheus + Grafana** monitoring with 15 days of history
- **Uptime Kuma** uptime alerts + status page
- **Jellyfin** with NVIDIA hardware transcoding
- **Immich** photo server with family accounts
- **TV box**: an old POS terminal turned Jellyfin kiosk
- **Tunarr** for live-TV-style movie channels
- **Docker Compose** with GPU passthrough
- **Tailscale** for secure remote access
- Hardened: firewall, SSH keys, least-privilege users

## 🗺️ Roadmap

- [x] Control tower: dashboard + uptime monitoring
- [ ] Reverse proxy
- [ ] Network-wide ad blocking
- [ ] Home Assistant
- [ ] NAS + 3-2-1 backups
- [x] Immich (my own Google Photos)
- [ ] Security cameras
- [ ] Proxmox lab + self-hosted web server
- [ ] Learning cluster on the micro PCs
- [ ] Local AI assistant ("Kobai"), testing on the gaming PC
- [ ] Make it look cool 😎

## 📓 Build Logs

- [Day 1 — P520 GPU media server](logs/day-01.md)
- [Day 2 — Tower: Proxmox on the OptiPlex](logs/day-02.md)
- [Day 3 — V.I.S.I.O.N: monitoring + dashboard](logs/day-03.md)
- [Day 4 — TV box, lockdown + local AI](logs/day-04.md)
- [Day 5 — Photo server, local AI + media player](logs/day-05.md)
- [Day 6 — Remote access + server hardening](logs/day-06.md)
