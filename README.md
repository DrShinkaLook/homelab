# 🖥️ Kobi's Homelab

Break was coming up, and instead of doomscrolling and sending out job and internship applications all day, I wanted to spend my time on something that actually makes me happy. Meanwhile I had a closet full of servers and workstations just taking up space, and my parents needed somewhere to store their stuff. So I ran Ethernet all the way up to my room, drilling through the attic framing and down into my wall, and started building.

I'm doing this to learn Linux, stop paying for streaming, and actually put these machines to use. Some of this hardware used to be part of the 18-node setup on my resume. I had to shut it all down and wipe it because we were moving... and then we never moved. So here I am, back at it. The goal is to build my own datacenter, and maybe one day own a real one.

## 📸 The Setup

![The wall dashboard](dashboard/wall.png)
*"KhD // cold aisle", the wall dashboard. Shown with demo numbers*

![Homelab map](homelab-diagram.png)
*The plan as of Dec 11. What's real today is in [Fleet](docs/FLEET.md)*

![The setup](setup.jpg)
*OptiPlexes stacked up, the laptop I run everything from, and the switch*

![The servers](servers.jpg)
*The ThinkStation lineup*

## 🧰 Hardware

### Servers
| Device | Qty | Role |
|---|:-:|---|
| Lenovo ThinkStation P520 (Xeon, RTX 3060 Ti) | 1 | GPU + media server |
| Lenovo ThinkStation P510 (Xeon, RTX 3060 Ti) | 1 | Photo server (Immich) |
| Lenovo ThinkStation P510 | 1 | Spare |
| Lenovo ThinkStation P520 | 1 | Down, needs a power supply |
| Dell PowerEdge R330 | 1 | Not set up yet |
| Dell PowerEdge R630 | 1 | Not set up yet, planned VM lab |

### Small Nodes
| Device | Qty | Role |
|---|:-:|---|
| Dell OptiPlex 5050 (i5) | 2 | Minecraft server / Proxmox + dashboard |
| Beelink Mini S | 1 | Spare |
| Oracle micro PC | 5 | One TV box, four spare |
| Raspberry Pi 3 | 1 | Ad blocking (planned) |

### Storage & Network
| Device | Qty | Role |
|---|:-:|---|
| 4TB + 2TB hard drives | 1 each | Photo library + nightly copy |
| OWC Mercury Elite Pro Dual | 2 | Retired, stopped working over USB |
| 24-port Ethernet switch | 2 | Network backbone + spare |

### Workstations & Extras
| Device | Qty | Role |
|---|:-:|---|
| Gaming PC (RTX 3060 Ti + 2060) | 1 | Daily driver + local AI |
| Laptop | 1 | Control station |
| Monitors | — | Consoles + dashboard display |
| Amazon Echo Dot (3rd Gen) | 1 | Smart home voice (moving to local voice control) |

## ✅ Running Now

- **Ubuntu Server** on the P520
- **Proxmox VE** hypervisor on the Tower (OptiPlex)
- **Homepage** dashboard that opens by itself on its own screen at power-on
- **Immich** photo server for the family, with a nightly second copy
- **Local AI**: Qwen4-35B on the gaming PC at 21.4 tokens a second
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
- [x] Immich (my own Google Photos)
- [ ] Restore test, then a photo copy on a second PC
- [ ] NAS + 3-2-1 backups
- [ ] Security cameras
- [ ] Proxmox lab + self-hosted web server
- [ ] Learning cluster on the micro PCs
- [x] Local AI model running on the gaming PC
- [ ] Local AI assistant ("Kobai") with tools and voice
- [x] Make it look cool 😎

## 📚 Docs

- [Master roadmap](docs/MASTER_ROADMAP.md): start here
- [Questions](docs/QUESTIONS.md): what's still undecided or unchecked
- [Verification](docs/VERIFICATION.md): how the docs were checked
- [Fleet](docs/FLEET.md) · [Architecture](docs/ARCHITECTURE.md) · [Runbooks](docs/RUNBOOKS.md) · [Qwen4 runbook](docs/RUNBOOK_qwen4_node.md)
- [Jarvis stack](docs/JARVIS_STACK.md) · [Production upgrades](docs/FAANG_UPGRADES.md) · [Contradictions](docs/CONTRADICTIONS.md) · [Changelog](docs/CHANGELOG.md)

## 📓 Build Logs

- [Day 1 — P520 GPU media server](logs/day-01.md)
- [Day 2 — Tower: Proxmox on the OptiPlex](logs/day-02.md)
- [Day 3 — Monitoring + dashboard](logs/day-03.md)
- [Day 4 — TV box, lockdown + local AI](logs/day-04.md)
- [Day 5 — Photo server, local AI, and a media player](logs/day-05.md)
- [Day 6 — Remote access + server hardening](logs/day-06.md)
- [Day 7 — Backup timer, a 35B model at home, and a wall screen](logs/day-07.md)
