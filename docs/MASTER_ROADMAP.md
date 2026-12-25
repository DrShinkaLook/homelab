# KhD Homelab: Master Roadmap

> **Security rule for this repo:** no IPs, MACs, hostnames, ISP, location, usernames, passwords, or keys in any committed file. Placeholders only (`100.x.y.z`, `192.168.x.x`).

> **Truth status:** `VERIFIED` confirmed by the owner or by output from the machine · `MEASURED` a real number from this lab · `UNVERIFIED` not checked yet · `PROPOSED` an idea, not agreed · `REJECTED` ruled out or deferred, with the reason · ❓ unknown

**Progress:** ✅ done · 🔧 in progress · 📋 planned · 🧪 needs hardware first · ❓ unknown

| Doc | What it answers |
|---|---|
| [QUESTIONS.md](QUESTIONS.md) | What the owner still has to decide or check |
| [VERIFICATION.md](VERIFICATION.md) | Proof this doc set was checked, and what's still unproven |
| [FLEET.md](FLEET.md) | What hardware exists and what it does |
| [ARCHITECTURE.md](ARCHITECTURE.md) | How local AI is laid out |
| [RUNBOOK_qwen4_node.md](RUNBOOK_qwen4_node.md) | Run and fix Qwen4 |
| [RUNBOOKS.md](RUNBOOKS.md) | Immich, Jellyfin, LiteLLM, Tailscale, dashboard screen |
| [JARVIS_STACK.md](JARVIS_STACK.md) | Modes, voice, images, notes, first agent (Phase 5) |
| [FAANG_UPGRADES.md](FAANG_UPGRADES.md) | IaC, SLOs, backups, security, best value, skip list |
| [CONTRADICTIONS.md](CONTRADICTIONS.md) | Every conflict and how it was resolved |
| [CHANGELOG.md](CHANGELOG.md) | What changed, and when |
| ADRs [001](ADR-001-path-a-vs-path-b.md) · [002](ADR-002-qwen4-vs-qwen38-27b.md) · [003](ADR-003-llamacpp-rpc-vs-vllm.md) · [004](ADR-004-jarvis-harness-vs-open-webui.md) · [005](ADR-005-proxmox-status.md) · [006](ADR-006-immich-p510-gpu.md) | Decisions and why |

**Design rule:** the machines are off when they aren't in use. Nothing here assumes 24/7 uptime.

---

## Phase 1: Foundation ✅
- [x] DHCP reservations, Tailscale, no router port-forwards `VERIFIED`
- [x] Jellyfin with NVENC on P520 #1, Tunarr, kiosk on an Oracle micro `VERIFIED`
- [x] Proxmox VE on OptiPlex #2 with the `apps` container (Homepage, Prometheus, Grafana, Uptime Kuma) `VERIFIED` running Dec 25
- [x] Dashboard opens by itself on the OptiPlex's own screen at power-on `VERIFIED` service running (picture on the screen `UNVERIFIED`)
- [x] Immich on P510 #1: 4TB library disk, 2TB second copy, family accounts, Tailscale access `VERIFIED`
- [x] Nightly copy moved from cron to a systemd timer; manual run succeeded `VERIFIED`
- [x] Immich writes database dumps, and they sit inside the folder that gets copied `VERIFIED` two dumps seen
- [x] SSH key-only, root login off, auto-updates on the Immich box `VERIFIED`
- [x] **Qwen4-35B-A3B Q4_K_M (uncensored) on the Gaming PC: 21.4 tok/s, 16K context, 32GB RAM** `MEASURED`
- [x] LiteLLM router installed on the Gaming PC `VERIFIED` (both models answering through it: `UNVERIFIED`)
- [x] New wall screen "KhD // cold aisle" built, tested against a real Prometheus with one machine off. Not on the screen yet `UNVERIFIED`
- [x] Minecraft server on OptiPlex #1 `VERIFIED`

---

## Phase 2: Now 🔧

### Preflight: 3 checks first
| # | Check | How | Stop if |
|---|---|---|---|
| 1 | Spare RAM type `UNVERIFIED` | Read the sticker. The **first letter after the dash** is the type: `PC4-2400T-RD1-11` = **R** = registered. Compare with `sudo dmidecode -t memory` on a ThinkStation | It isn't **R**. Don't install it |
| 2 | Is P510 #1's 3060 Ti idle? `UNVERIFIED`, probably yes | `nvidia-smi` while Immich scans faces (Administration → Job Queues) | A process is using it. Then there's no free GPU |
| 3 | 2FA on the account that signs in to Tailscale `UNVERIFIED` | That account's security settings | It's off. Turn it on before anything else |

### The 5 things, in order
| # | Do | Why | Time | Cost |
|---|---|---|---|---|
| 1 | **[Restore test](RUNBOOKS.md#restore-test)**: database and photos | You don't have a backup until you've restored it | 1-2 h | $0 |
| 2 | **Close the [Docker/UFW gap](FAANG_UPGRADES.md#docker-published-ports-skip-ufw)** on the Immich box | "Port audit clean" was false. Docker publishes ports past UFW | 30 min | $0 |
| 3 | **Copy the photos to a second PC** ([FLEET P13](FLEET.md#proposed-fleet-additions)) | Both copies share one PC, one power supply, one room. Backblaze is off the table for now (no income) | 2 h | $0 |
| 4 | **Pi-hole on the Pi 3** | Idle hardware, whole house benefits, teaches DNS. [Read the catch first](FAANG_UPGRADES.md#pi-hole-catch) | 45 min+ | $0 |
| 5 | **One Ansible playbook** that hardens the Immich box | Reusable, and the strongest resume item here | 2-3 h | $0 |

#1 tells #3 what to back up. #2 is free and fast. #4 is a quick win. #5 pays off for years.

### Also in Phase 2
- [ ] Move Immich's database dump to an hour the box is usually on (it defaults to 2 AM and is skipped when off)
- [ ] Prove the timer catches up after a night powered off
- [ ] Finish SSH on P520 #1 and OptiPlex #2: they already have keys and a firewall, but **password login is still on** `VERIFIED` for OptiPlex #2 (root signs in with a password)
- [ ] Test IPv6 inbound from cellular with Tailscale off
- [ ] Check git history for the excluded handoff file; rotate the Immich DB password if it's there
- [ ] Confirm both models answer through LiteLLM
- [ ] Hardware audit: fill the `UNVERIFIED` rows in [FLEET.md](FLEET.md)
- [ ] *Optional, gated on check 1:* 16GB in P510 #1, then Qwen4 there with **IQ3_XXS**. Q4_K_M does not fit at 16GB. [ADR-006](ADR-006-immich-p510-gpu.md) says it isn't needed: the Gaming PC stays the host
- ~~Skip UFW on LAN-only machines~~ **SUPERSEDED** by the [Ansible baseline](FAANG_UPGRADES.md#security-as-code)

**Not in Phase 2:** bots and agents. They are Phase 5, by the owner's decision.

### What is actually reachable
| Claim | True for | Not true for |
|---|---|---|
| "Nothing exposed to the public internet" | The Immich box, over IPv4 | The fleet. Earlier notes put Minecraft on a public tunnel service `UNVERIFIED` |
| "The router blocks inbound" | IPv4 | IPv6 is `UNVERIFIED` |
| "UFW gates it" | SSH | Anything Docker publishes |

---

## Phase 3: Solid basics 📋
- [ ] 3-2-1 backups with an **automatic monthly restore test**
- [ ] Pi-hole for the whole house (if #4 above only covered some devices)
- [ ] Reverse proxy + SSO: **deferred until something is exposed publicly**, mandatory before that
- [ ] Tunarr channels into Jellyfin Live TV (Tunarr has run since Day 1; only the hookup is left)
- [ ] Disk health + watchdog: SMART checks, disk-full alerts
- [ ] Second Oracle micro as another dashboard screen
- [ ] P520 #2 power supply (deferred, see [skip list](FAANG_UPGRADES.md#skip-list))
- [ ] Demo Immich for cousin: **fake data only (HIPAA)**, separate instance and database. [Rules](FAANG_UPGRADES.md#compliance-note-the-demo-immich)
- [ ] VLANs, **mandatory before cameras** (managed switch ❓)

---

## Phase 4: Real infrastructure 🧪
Order: **Virtualize → IaC → GitOps → k3s → CI/CD → LGTM → Security-as-code → AI serving**

> ### ⚠️ Open question: Proxmox
> **Answered:** it exists. Proxmox VE is running on OptiPlex #2 with the `apps` container `VERIFIED` (Dec 25 output). The old "everything is bare-metal Docker" line was wrong.
>
> **Still open:** that box is a 4-core i5 with 8GB. Phase 4 needs a **capable** Proxmox host, and none has been chosen. The R630 (64GB `UNVERIFIED`, no GPU, loud) is the only candidate. **Phase 4 does not start until this is decided.** [ADR-005](ADR-005-proxmox-status.md)

| Gate | Question | Status |
|---|---|---|
| G1 | Which box is the capable Proxmox host? | Open |
| G2 | RAM: spare sticks usable? R630 really 64GB? | Open |
| G3 | Is a 3060 Ti usable for passthrough on a box with enough RAM? | Open. No box has both today |

A RAM upgrade on a ThinkStation doesn't close G1. **Don't start k3s or GPU passthrough on an 8GB node.**

- [ ] Virtualize · [ ] Terraform + Ansible · [ ] ArgoCD/Flux + SOPS · [ ] k3s · [ ] Gitea Actions · [ ] Loki/Tempo/Mimir · [ ] Compliance audit on every host · [ ] HAMi, Kaito, llm-d

---

## Phase 5: AI and app projects 📋
- [ ] **All agent and bot loops**, starting with the [FB Marketplace MVP](JARVIS_STACK.md#first-agent-mvp-phase-5)
- [ ] Voice: Whisper + Piper/Kokoro · Images: Flux/SDXL
- [ ] Notes search over an Obsidian vault `PROPOSED`
- [ ] Auto job-applier, trend scanner, Discord bot
- [ ] Video-LLM project, 3D ASCII art, OSINT tooling, portfolio site

---

## Guiding principles
- **Match the model to the metal** — don't force a 35B model onto an 8GB box; right-size it.
- **One deeply-finished pattern beats five half-built ones.**
- **Declarative over hand-built** — the long-term goal is that nothing changes except through git.
- **Secrets never touch git** — SOPS/age or a secrets manager, always.
- **Back up, then verify the restore.**
- **Harden continuously, not once** — security as an idempotent, auditable process.
- **Log every milestone** in `logs/day-XX.md`, sanitized.
