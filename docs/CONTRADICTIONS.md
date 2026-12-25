# Contradictions and How They Were Resolved

> **Truth status:** `VERIFIED` confirmed by the owner or by output from the machine · `MEASURED` a real number from this lab · `UNVERIFIED` not checked yet · `PROPOSED` an idea, not agreed · `REJECTED` ruled out or deferred, with the reason · ❓ unknown

**Sources**
- **File 1:** `README.md` ("Kobi's Homelab")
- **File 2:** `ROADMAP.md` ("KhD Homelab — Master Roadmap & Table of Contents")
- **File 3:** the Qwen4 guide pasted in chat on Dec 24, plus the "FAANG upgrades" list. The full chat log behind it wasn't available, so File 3 is cited by section, not line
- **GT:** the ground truth in the Dec 24 brief · **Logs:** `logs/day-01` to `day-06`

`L` = line number.

## A. Needs your answer
| # | Conflict | Sources | Handling |
|---|---|---|---|
| 1 | **Proxmox:** running on the Tower vs "everything is bare-metal Docker" | F1 L53 vs F2 L13 | ⚠️ **Half open.** It exists: Proxmox is running on OptiPlex #2 `VERIFIED` Dec 25. Still open: which box is the *capable* host for Phase 4. [ADR-005](ADR-005-proxmox-status.md) |
| 2 | **Which P510 has the 3060 Ti**, and is it the Immich box? | GT says "ThinkStation P510"; fleet has two | ✅ **Resolved:** it's the Immich P510 (owner confirmed). Opens photos-vs-AI: [ADR-006](ADR-006-immich-p510-gpu.md). Does not block tonight |
| 3 | **P510 #2 RAM:** 8GB vs 16GB | F2 L24 says 8GB; Dec 24 handoff notes and Day 5 say "16GB + GPU" | ✅ **Resolved:** all four ThinkStations are 8GB; the "16GB + GPU" handoff note was wrong; spare RAM on hand; upgrade in progress |

## B. File 1 vs File 2
| # | Conflict | Sources | Resolution |
|---|---|---|---|
| 4 | **Pi 3 ad blocking:** done or planned? | F1 L34 lists it as the Pi's *role*; F2 L55 "Pi-hole" planned | **Planned (Phase 3).** File 1 never says it's running: it's absent from "Running Now" (L50-62) and unticked at L68. The brief read L34 as status. The hardware is real, the service isn't built. Earlier plans used AdGuard Home; pick one |
| 5 | **GPUs "not yet inventoried"** | F2 L14, L46 vs F1 L22 + GT | File 2 wrong. The audit is now "usable for passthrough, and what RAM feeds it" |
| 6 | **Fleet size** | F1 L20-48 vs F2 L21-27 | File 1's list is authoritative. [Reconciliation](FLEET.md#reconciliation-note) |
| 7 | **P510 role:** backups vs Immich | F1 L24 vs F2 L23 | Immich (Day 5, Day 6) |
| 8 | **P520 #2 role:** photos + cameras vs virtualization/AI | F1 L23 vs F2 L24 | Neither until the PSU is fixed. Photos went to the P510 |
| 9 | **Immich:** not done vs done | F1 L71 vs F2 L35 | Done. README is out of date |
| 10 | **Tunarr:** running vs planned | F1 L59 vs F2 L58 | Both: running since Day 1; hooking it into Jellyfin Live TV is what's left (Day 4 L31) |
| 11 | **Beelink:** dashboard + monitoring | F1 L32 vs L54-56, Day 3 | Role never happened. Those run on the Tower. Unassigned |
| 12 | **OWC enclosures:** "External backup drives" | F1 L39 vs Dec 23 testing | Retired. Two PCs, two OSes, two cables, zero USB enumeration |
| 13 | **Monitoring stack** missing from File 2 | F1 L54-56 | Added to Phase 1 |
| 14 | **"Logs day-03 → day-06"** | F2 L43 | Day 1 and 2 exist too. README's index (L78-83) stops at Day 4 |

## C. Claims that were wrong in every file
| # | Claim | Where | Correction |
|---|---|---|---|
| 15 | "Port audit clean", Immich "gated by the firewall" | F2 L42, Day 6 L30 | **Wrong.** Docker-published ports bypass UFW, so Immich answered the LAN whatever the rules said. ✅ `logs/day-06.md` corrected: *"SSH is gated by UFW. Immich's port is published by Docker, which bypasses UFW; needs its own rule."* The rule itself is still to do: [fix](FAANG_UPGRADES.md#docker-published-ports-skip-ufw) |
| 16 | "Nothing exposed to the public internet" | Day 6 L7 | True for the Immich box over IPv4, **not fleet-wide**: earlier notes have Minecraft on a public tunnel service. **IPv6 inbound = ❓ untested.** Both are now in the roadmap's security section |
| 17 | Nightly backup runs at 3 AM | F2 L36 | Only if the box was on. ✅ Replaced with a timer that catches up `VERIFIED` installed, catch-up `UNVERIFIED`. The time is on the box's own clock, which may be UTC |
| 18 | "Skip UFW on LAN-only machines, the router blocks inbound" | F2 L51, Day 6 L40 | 🏷️ **SUPERSEDED** by the [Ansible baseline](FAANG_UPGRADES.md#security-as-code). Line kept and tagged in all three places. It never covered other devices on the LAN, or IPv6 |

## D. File 3 vs reality
| # | File 3 / brief says | Found | Resolution |
|---|---|---|---|
| 19 | Start Path A "tonight" on the P510/P520 | 8GB each; the model needs 16GB+ | Superseded by #33. Running on the Gaming PC |
| 20 | IQ3_XXS / IQ2_XXS from `benthecarman/...` | That repo starts at IQ4_XS. Both files are in `spellbreak/...` | ✅ Runbook command uses `spellbreak/...` |
| 21 | `dealignai/...-ABLITERATED-GGUF` | Real name is `...-UNCENSORED-GGUF` | ✅ Corrected in ARCHITECTURE |
| 22 | `Abiray/...-i1-GGUF` | Found after all: IQ3_M, IQ4_XS, Q4_K_M | ✅ Listed. My earlier "not found" was wrong |
| 23 | `-ngl 99` "offloads as much as fits; experts stay in RAM" | It's a maximum, and setting it turns auto-fit off. Experts stay in RAM only with `--n-cpu-moe` / `--cpu-moe` | ✅ Flag added |
| 24 | `--no-mmap` in the launch line | Works against streaming the engram table, and **current llama.cpp removed the flag** | ✅ Dropped. Equivalent is `--load-mode none` |
| 25 | ~55 tok/s, ~1,100 tok/s prefill | Guide not located | ✅ Replaced by a real number: **21.4 tok/s** `MEASURED` on this lab |
| 26 | `--tensor-split 6,8` alone | The Gaming PC's 2060 would join the split | ✅ `--device` added to every Path B command |
| 27 | Gaming PC's 3060 Ti had no job | GT puts two cards there | ✅ Path A proof host. Free again after Stage 2 |
| 28 | Batch model on the P520's 3060 Ti | That card is Jellyfin's transcoder (Day 1 L6, Day 4 L7) | Off-hours only |
| 29 | DeepSeek-R1 32B on a ThinkStation | ~20GB at Q4. Impossible at 8GB; loads barely at 16GB | ✅ 14B practical on a ThinkStation, 32B overnight batch only, 32B proper only on the Gaming PC |
| 30 | GPU passthrough into k3s on Proxmox | The RAM box has no GPU, the GPU boxes have no RAM | [ADR-005](ADR-005-proxmox-status.md) |
| 31 | Local ZFS snapshots | Photo drives are ext4 by the OWC rule | ✅ Restic covers it until ZFS exists on a new box |
| 32 | Immich 99.5% availability | Lab is powered off when unused | SLO scoped to a service window |
| 33 | Path A blocked on 8GB | Owner has spare RAM | File 3 said Path A was blocked on 8GB. Partially unblocked: owner has spare RAM. Path A Stage 1 runs on the Gaming PC tonight; Stage 2 on the upgraded ThinkStation. The 8GB block is no longer absolute |

## E. Found in the Dec 24 update pass
| # | Issue | Handling |
|---|---|---|
| 34 | The update brief gives two answers for 16GB: "Q4_K_M is the sweet spot" and "use IQ3_XXS/IQ2_XXS, Q4_K_M at 32GB" | Q4_K_M needs ~21-22 GiB live and doesn't fit 16GB + 8GB after the OS. The second answer is used everywhere |
| 35 | "Either P510 or P520 can host Qwen4 after the upgrade" | On paper. In practice P520 #1 is Jellyfin, P520 #2 has no PSU, P510 #1 is Immich, P510 #2 is unaccounted for. [Decision table](ARCHITECTURE.md#which-thinkstation-gets-the-ram) |
| 36 | LiteLLM config started without a key | Current LiteLLM (tested on 1.115.0) refuses to. Master key added to setup, MVP script and runbooks |
| 37 | Spare RAM type | `UNVERIFIED` | ThinkStations need registered ECC DDR4. The type is the **first letter after the dash** (`PC4-2400T-RD1` = R), not the last letter. [Check first](FLEET.md#before-you-move-any-ram) |
| 38 | `khd-homelab-handoff.md` sat beside the repo files | **Excluded from the repo.** It contains real IPs and a password. If it was ever committed, change that password; deleting the file doesn't remove it from git history |
| 39 | Hostnames and usernames in committed files | `logs/day-04.md` (username, account names, a hostname) and `ROADMAP.md` (two hostnames) cleaned |
| 40 | Two files both claimed to be the "single source of truth" | `ROADMAP.md` now points to `docs/MASTER_ROADMAP.md`. Line numbers unchanged |

## F. The 14 review findings (Dec 25)
| # | Finding | Label | Where it stands |
|---|---|---|---|
| 41 | The 2TB "backup" is in the same PC as the 4TB | `VERIFIED` | A copy, not a backup. Off-site is roadmap #3 |
| 42 | The database may not be in the nightly copy | `VERIFIED` **it is** | Dumps sit in `/srv/photos/backups`, and the job copies all of `/srv/photos`. **The open blocker is now the restore test** |
| 43 | The nightly copy skips nights the box is off | `VERIFIED` fixed | Timer installed. Immich's own 2 AM dump still skips; move its hour |
| 44 | "Port audit clean" is false | `VERIFIED` | Docker bypasses UFW. LAN gap, not a public breach. Rule still to add |
| 45 | Q4_K_M won't fit at 16GB | Calculated | 21.4 tok/s was on 32GB. IQ3_XXS at 16GB |
| 46 | Spare RAM type unknown | `UNVERIFIED` | Don't install, don't plan around it |
| 47 | R630's 64GB unknown and unused | `UNVERIFIED` | QUESTIONS Q14 |
| 48 | Dashboard runs on a box that's off when unused | `PROPOSED` fix | Beelink, if it matters |
| 49 | SSH hardening only on the Immich box | Partly right | P520 #1 and OptiPlex #2 already have keys and a firewall (Day 1, Day 2). Missing: **password login is still on**, `VERIFIED` for OptiPlex #2 |
| 50 | "Machines off" vs "AI always available" | Decision | Machines off wins. Gaming PC is the AI host |
| 51 | R330 could hold a second local copy | `PROPOSED` | Free, but still the same house |
| 52 | ext4 has no snapshots; Restic covers it | `VERIFIED` gap | **Restic isn't installed yet**, so nothing covers it today |
| 53 | Tailscale login 2FA | `UNVERIFIED` | Preflight check 3 |
| 54 | P510 #1's 3060 Ti may not be idle | `UNVERIFIED` | Stock Immich leaves GPU use off, so probably idle. Preflight check 2 |

## G. Where the Dec 25 brief didn't match reality
| # | Brief said | Found | Used |
|---|---|---|---|
| 55 | RAM label "ends in R" | Type is the first letter after the dash | Corrected everywhere |
| 56 | 4TB USB drive ~$70-80 | $160-250 in Dec 2026 | Neither for now. Second PC first (FLEET P13) |
| 57 | Registered 16GB ~$30-50 used | $55-110 used | Updated |
| 58 | B2 ~$3-6/month for a subset | ~$0.15/month for the **whole** 29GB library | `REJECTED` for now anyway: no income |
| 59 | Me-Daniel "refuses none of 124" | True with thinking on. **6 with thinking off** (hand-checked) | Both numbers shown |
| 60 | Architecture table makes the three-PC pool the main Qwen4 setup; elsewhere it's one PC | They conflict | One PC is the daily setup, the pool is a `PROPOSED` experiment |
| 61 | P510 #1 is the next Qwen4 node; also "its 3060 Ti is for something else" | They conflict | Gaming PC stays. Stage 2 is optional, behind [ADR-006](ADR-006-immich-p510-gpu.md) |
| 62 | Splitting never helps speed | True when the model fits one GPU. Here it runs mostly from RAM, so three GPUs *might* win | Marked unknown until tested |
| 63 | Pi-hole in 45 minutes | True for one PC. For the whole house, many provider routers block the DNS change | [Catch documented](FAANG_UPGRADES.md#pi-hole-catch) |
| 64 | Splitting a model adds speed or intelligence; Obsidian makes it smarter | Neither. Splitting adds capacity. Obsidian is lookup (RAG), not training | [Splitting](ARCHITECTURE.md#does-splitting-a-model-across-pcs-make-it-faster-or-smarter) · [Obsidian](JARVIS_STACK.md#can-obsidian-make-it-smarter) |

## Still unverified
Every open item, with the command or question that settles it, is in [QUESTIONS.md](QUESTIONS.md). Includes: spare RAM type, IPv6 inbound, Minecraft tunnel, P510 #2, R630's 64GB, Tailscale 2FA, whether P510 #1's GPU is idle.
