# Fleet

> No IPs, MACs, hostnames, location, usernames, passwords or keys. Placeholders only.

> **Truth status:** `VERIFIED` confirmed by the owner or by output from the machine · `MEASURED` a real number from this lab · `UNVERIFIED` not checked yet · `PROPOSED` an idea, not agreed · `REJECTED` ruled out or deferred, with the reason · ❓ unknown

## GPUs
| GPU | Lives in | Job | Status |
|---|---|---|---|
| RTX 3060 Ti 8GB | Gaming PC | **Qwen4 host** | `MEASURED` 21.4 tok/s |
| RTX 2060 6GB | Gaming PC | 7B router / quick chat. Never pooled with a 3060 Ti | `VERIFIED` present |
| RTX 3060 Ti 8GB | P510 #1 (Immich box) | None assigned | `VERIFIED` present, idle `UNVERIFIED` |
| RTX 3060 Ti 8GB | P520 #1 | Jellyfin NVENC transcoder | `VERIFIED` |

## Compute
| Device | RAM | OS | Role | Status |
|---|---|---|---|---|
| Gaming PC (i9-12900K) | 32GB DDR5 | Windows 10 | Daily driver, Qwen4 host, LiteLLM router | `VERIFIED` |
| ThinkStation P510 #1 (Xeon) | 8GB | Ubuntu Server | Immich | `VERIFIED` |
| ThinkStation P510 #2 (Xeon) | 8GB | Windows ❓ | None. An earlier working note says it was online on Tailscale on Dec 25; location not confirmed | `UNVERIFIED` |
| ThinkStation P520 #1 (Xeon W) | 8GB, one stick | Ubuntu Server | Jellyfin, Tunarr | `VERIFIED` |
| ThinkStation P520 #2 (Xeon) | 8GB | none | None. **Dead power supply** | `VERIFIED` |
| OptiPlex 5050 #1 (i5-6500) | 16GB | ❓ | Minecraft server | `VERIFIED` |
| OptiPlex 5050 #2 "Tower" (i5-6500) | 8GB | Proxmox VE | Dashboard, monitoring, dashboard screen | `VERIFIED` |
| PowerEdge R630 | 64GB `UNVERIFIED` | none | Unused. Loud, no GPU | `VERIFIED` owned |
| PowerEdge R330 | ❓ | none | Unused | `VERIFIED` owned |
| Oracle micro #1 (Atom, 4GB) | 4GB | Debian | Jellyfin TV box | `VERIFIED` |
| Oracle micro #2-5 (Atom) | 4GB `UNVERIFIED` | ❓ | Unused. Fine for screens, useless for AI | `VERIFIED` owned |
| Beelink Mini S | ❓ | ❓ | Unused | `VERIFIED` owned |
| Raspberry Pi 3 | 1GB | none | Pi-hole planned, not built | `VERIFIED` owned |
| Laptop | ❓ | Windows | Control station | `VERIFIED` |

> **The core Phase 4 tension:** the R630 has the RAM and no GPU. The ThinkStations have the GPUs and no RAM.

## Storage, network, extras
| Device | Status |
|---|---|
| 4TB HDD (photo library) + 2TB HDD (second copy), both ext4, both in P510 #1 | `VERIFIED` |
| Second 2TB HDD, tested good, unused | `VERIFIED` |
| 1.8TB HDD (media) in P520 #1 | `VERIFIED` |
| 1.8TB HDD, failed SMART on Day 1 | Retired |
| OWC Mercury Elite Pro Dual x2: no USB enumeration on two PCs, two OSes, two cables | Retired |
| 24-port switch x2: one live, one spare. Managed or not ❓ (an early note says unmanaged) | `UNVERIFIED` |
| Echo Dot (3rd gen), stock | `VERIFIED` |
| Spare RAM sticks, type unknown | `UNVERIFIED` **Do not install** |

**OWC rule, if one ever works again:** independent (IND) mode only, drives stay plain whole-disk ext4. RAID 0/1/SPAN wipes them.

## Before you move any RAM
1. **Read the sticker.** Example: `8GB 1Rx8 PC4-2400T-RD1-11`. The first letter after the dash that follows the speed is the type.

| Letter | Type | ThinkStation P510 |
|---|---|---|
| **R** | Registered ECC (RDIMM) | ✅ the only type Lenovo lists for it |
| L | Load-reduced | ❌ |
| E | Unbuffered ECC | ❌ |
| U | Desktop | ❌ |
| S | Laptop | ❌ doesn't fit |

2. **Don't mix** types in one box. The Gaming PC's DDR5 doesn't fit either.
3. **More sticks beat one big stick.** Each adds a memory channel, and Qwen4's speed depends on RAM bandwidth when its experts live there.
4. Power off, unplug, follow the slot diagram inside the side panel, then confirm with `free -h`.

---

## PROPOSED FLEET ADDITIONS
Everything here is `PROPOSED`. Nothing is agreed. Prices checked Dec 25, 2026, except where marked *est.* Budget is under $150 total.

| # | What | Why | Cost | Benefit | Risk | Depends on | Call |
|---|---|---|---|---|---|---|---|
| P1 | **Backblaze B2** for the whole photo library | Real off-site copy | $6.95/TB/month, first 10GB free: **about $0.15/month for 29GB** | Survives fire, theft, surge | Lose the Restic password and it's gone | Restore test first | `REJECTED` for now: no income yet. Look again later |
| P2 | USB-SATA dock + the **spare 2TB drive**, kept at a relative's | Offline copy without buying a drive | $20-35 *est.* | Uses a drive you own | Only as fresh as your last visit | none | **Buy when there's money**, cheapest true off-site copy |
| P3 | New 4TB USB drive at a relative's | Same as P2 | **$160-250** (the old $70-80 figure is out of date) | Simple | Breaks the budget by itself | none | **Skip**, use P2 |
| P4 | 16GB DDR4 registered ECC | Qwen4 on P510 #1 | **$55-110 used** (not $30-50) | Frees the Gaming PC's 3060 Ti | Lower-quality model than today | Spare sticks fail the label check **and** ADR-006 says yes | **Buy later** |
| P5 | Small UPS for the Immich box | Clean shutdown on a power cut | $60-100 *est.* | Protects the photo database | Battery wears out in 3-5 years | none | **Buy later**, first pick once there's money |
| P6 | Managed switch | VLANs | $30-120 *est.* | Required before cameras | Misconfiguring it can cut the network | Router must support VLANs ❓ | **Buy later**, with cameras |
| P7 | Beelink as an always-on dashboard | The Tower is off when not in use | $0, 5-10W *est.* | Dashboard always up | One more thing to patch | Beelink works ❓ | **Try later**, if you miss it |
| P8 | R330 as a second local backup target | A copy in a different PC | $0 + power | Survives the Immich PC dying | Same house, unknown drives | R330 audit | **Try later** |
| P9 | Smart plug with power monitoring | See what the R630 really costs to run | $10-20 *est.* | Turns "loud and hungry" into a number | Never cut power to a running server with it | R630 audit | **Buy later** |
| P10 | P520 #2 power supply | Brings back the cleanest AI node | $80-120 *est.* | An empty box for Qwen4 | Most of the budget; Lenovo-specific part | Confirm it's the PSU by swapping in P520 #1's | **Buy later** |
| P11 | 2.5GbE cards + switch | Faster model splitting | $80-150 *est.* | Little: splitting is limited by delay, not bandwidth | Money for no gain | Path B proven useful | **Skip** |
| P12 | Another GPU | 4th pool card | $150+ *est.* | None today | Already four GPUs, not enough RAM behind them | none | **Skip** |
| P13 | Encrypted copy on a **second PC you own**: P510 #2 if it's in another house, otherwise the Gaming PC | Takes the place of P1 for now | $0 | A copy that survives the Immich PC dying. Off-site only if that PC is | Same-house copy doesn't survive fire or theft; runs only when both PCs are on | Restore test first; where P510 #2 is ❓ (Q12) | **Do next** |

---

## Reconciliation note
Devices that appeared in one original source and not the other.

| Device | README (File 1) | Old roadmap (File 2) | Status |
|---|---|---|---|
| P510 #2 | ✅ (qty 2) | lumped with P520 | Owned, location unknown |
| P520 #2 | ✅ "PSU fix pending" | one P520 implied | Owned, broken |
| R330, R630 | ✅ | "PowerEdge server(s)" | Owned, not built |
| OptiPlex #2 / Tower | ✅ Proxmox | ❌ missing | Running |
| Beelink | ✅ "Dashboard + monitoring" | ❌ | Owned; that role never happened |
| Oracle micro #2-5 | ✅ | only 1 | Owned, not built |
| Raspberry Pi 3 | ✅ "Network-wide ad blocking" | device missing, Pi-hole planned | Owned, not built |
| Switches, Echo Dot, laptop | ✅ | ❌ | Present |
| OWC enclosures | ✅ "External backup drives" | ❌ | Retired |
| RTX 2060 | ❌ | ❌ | In the Gaming PC |

## Still unverified
Each one has a command or question in [QUESTIONS.md](QUESTIONS.md): spare RAM type · P510 #1's GPU idle · Tailscale account 2FA · P510 #2 · R630's 64GB · R330 and Beelink specs · switch type · IPv6 inbound · Minecraft tunnel
