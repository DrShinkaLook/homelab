# KhD Homelab — Master Roadmap & Table of Contents

> **SUPERSEDED by [docs/MASTER_ROADMAP.md](docs/MASTER_ROADMAP.md).** Kept for history; docs/CONTRADICTIONS.md cites its line numbers. Each milestone gets written up in the `logs/day-XX.md` files as it's finished.

**Status legend:** ✅ done · 🔧 in progress · 📋 planned · 🧪 stretch (needs hardware first)

> **Security rule for this repo:** no IPs, MACs, hostnames, ISP, location, usernames, passwords, or keys in any committed file. Placeholders only.

---

## ⚠️ Reality check (read before diving into Phase 4)
Most of the "FAANG-impressive" roadmap (Phase 4 below) assumes three things I don't have yet:
1. A **virtualization host running Proxmox** (currently everything is bare-metal Docker).
2. A **confirmed capable GPU** for passthrough + AI serving (GPUs not yet inventoried).
3. **More RAM** — the P510/P520 nodes are 8GB each; k3s + GPU workloads + a 35B MoE model need far more.

So the order is: finish the basics (Phase 2–3) and do a **hardware audit + RAM/GPU upgrade** first. Don't start k3s or GPU passthrough on an 8GB node. The advanced stack is the goal, not the next command.

---

## Fleet (roles, no network details)
- **Gaming PC** — i9-12900K, 32GB DDR5, Windows. Daily driver; candidate local-AI host *if* it has a usable GPU.
- **ThinkStation P510 #1** — 8GB RAM, Ubuntu Server. **Immich photo server.**
- **ThinkStation P510 #2 / P520** — 8GB RAM each. Reserved for virtualization / AI once upgraded.
- **Oracle micro (TV box)** — Atom quad, 4GB, Debian. Jellyfin kiosk.
- **Dell OptiPlex 5050** — Minecraft server.
- **PowerEdge server(s)** — on hand, not yet assigned.

---

## Table of Contents

### Phase 1 — Foundation ✅
- [x] Network: DHCP reservations set; **Tailscale** mesh VPN (no port-forwarding, private tailnet)
- [x] **Immich** photo server — Docker, drives as plain whole-disk ext4, `/srv/photos` (4TB) + `/srv/photos-backup` (2TB)
- [x] Immich nightly backup cron (`rsync`, no `--delete`)
- [x] Immich multi-user: shared Parents account + Grandparents account
- [x] Remote access to Immich over Tailscale (verified on cellular)
- [x] **Jellyfin** media server + kiosk micro (autologin + kiosk fixed, fake thermal-shutdown patched)
- [x] **Local AI "Kobai"** — Ollama + Qwen 9B on the gaming PC
- [x] **Minecraft** — self-hosted Fabric world (moved off Aternos)
- [x] **Security baseline** on Immich box: SSH key-only, root + password login disabled, UFW default-deny, unattended security upgrades, port audit clean
- [x] GitHub day-logs (`day-03` → `day-06`)

### Phase 2 — In progress / near-term 🔧
- [ ] **Hardware audit** — inventory GPUs (gaming PC, P510s, P520) + decide RAM upgrades
- [ ] **Kobai upgrade** — pick a realistic bigger/smarter model once GPU + RAM are known (Qwen4-35B-A3B only if a box clears ~22GB RAM + a real GPU; otherwise stay ~9–14B). Bigger context, RAG, web search, Open WebUI front-end
- [ ] **Tailscale 2FA** on the login account (the one door in)
- [ ] Reboot Immich box to clear pending kernel update
- [ ] Decide family remote access (invite to tailnet vs. public reverse proxy later)
- [ ] Repeat lightweight hardening (SSH keys + auto-updates) on the other Linux boxes — skip UFW/Fail2ban on LAN-only machines *(SUPERSEDED by the Ansible baseline)*

### Phase 3 — Solidify the basics 📋 ("unglamorous essentials")
- [ ] **3-2-1 backups with verification** — Restic → Backblaze B2 (offsite) + local snapshot + an automatic restore test. *A backup you haven't restored is a hope, not a backup.*
- [ ] **Pi-hole** — network-wide DNS ad-block
- [ ] **Reverse proxy + SSO** — Traefik/Caddy + Authelia for 2FA across services **(do this before exposing anything publicly)**
- [ ] **Dashboards** — build out the wall screen; keep Homepage current
- [ ] **Tunarr** — live-TV-style channels from the Jellyfin library
- [ ] **Disk health + watchdog** — monitor disk exhaustion, reclaim space predictably
- [ ] Immich instance for cousin — **FAKE/demo data only, no real patient data (HIPAA)**

### Phase 4 — Level up to "real infrastructure" 🧪 (gated on hardware)
*This is the resume-grade tier. Requires Proxmox host + confirmed GPU + more RAM first.*
- [ ] **Virtualize** — Proxmox on a capable node; keep existing Docker services running, migrate gradually (no wipe)
- [ ] **Infrastructure as Code** — Terraform (provision VMs/LXCs, Tailscale ACLs, DNS, firewall rules) + Ansible (idempotent host config & hardening)
- [ ] **Kubernetes** — k3s cluster (1 control-plane + 2 workers), Cilium networking, MetalLB, Traefik ingress, **GPU passthrough**
- [ ] **GitOps** — ArgoCD or Flux so `git push` is the only way anything changes. **Secrets via SOPS (age/KMS) or External Secrets — never plaintext in git**
- [ ] **CI/CD** — Gitea + Gitea Actions + local Docker registry; PR merge → ArgoCD sync / Ansible playbook → deploy
- [ ] **Observability (LGTM)** — Loki (logs) + Grafana + Tempo (traces) + Mimir/Prometheus (metrics) via an OpenTelemetry Collector; Alertmanager rules **unit-tested in CI** (`promtool test rules`)
- [ ] **Security as code** — Ansible-driven hardening across every host, nftables rules that cover Docker-published ports, VLAN segmentation (cameras/IoT · guest · servers), daily compliance-audit script
- [ ] **AI serving at scale** — GPU slicing (HAMi) to share one GPU across chat/embeddings/STT/OCR, Kaito for model deployment, llm-d for cache-aware routing

### Phase 5 — AI / App projects (backlog)
- [ ] FB Marketplace deal finder
- [ ] Auto job-applier
- [ ] Trend scanner / early-niche finder (Hugging Face, Dexscreener, dropshipping)
- [ ] Discord bot
- [ ] Video-LLM project ("videolens")
- [ ] 3D ASCII art project
- [ ] OSINT tooling exploration on the rig

---

## Guiding principles
- **Declarative over hand-built** — the long-term goal is that nothing changes except through git.
- **Secrets never touch git** — SOPS/age or a secrets manager, always.
- **Back up, then verify the restore.**
- **Harden continuously, not once** — security as an idempotent, auditable process.
- **Match the model to the metal** — don't force a 35B model onto an 8GB box; right-size it.
- **Log every milestone** in `logs/day-XX.md`, sanitized.
