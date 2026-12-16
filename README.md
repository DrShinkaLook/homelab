# 🖥️ Kobi's Homelab

Break was coming up, and instead of doomscrolling and sending out job and internship applications all day, I wanted to spend my time on something that actually makes me happy. Meanwhile I had a closet full of servers and workstations just taking up space, and my parents needed somewhere to store their stuff. So I ran Ethernet all the way up to my room, drilling through the attic framing and down into my wall, and started building.

I'm doing this to learn Linux, stop paying for streaming, and actually put these machines to use. Some of this hardware used to be part of the 18-node setup on my resume. I had to shut it all down and wipe it because we were moving... and then we never moved. So here I am, back at it. The goal is to build my own datacenter, and maybe one day own a real one.

## 📸 The Setup

![Homelab map](homelab-diagram.png)

![The setup](setup.jpg)
*OptiPlexes stacked up, the laptop I run everything from, and the switch*

![The servers](servers.jpg)
*The ThinkStation lineup*

## 🧰 Hardware

### Servers
| Device | Qty | Role |
|---|:-:|---|
| Lenovo ThinkStation P520 (Xeon, RTX 3060 Ti) | 1 | GPU + media server |
| Lenovo ThinkStation P520 | 1 | Photos + cameras (PSU fix pending) |
| Lenovo ThinkStation P510 | 2 | Backups |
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
| OWC Mercury Elite Pro Dual | 2 | External backup drives |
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
- [ ] Immich (my own Google Photos)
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
