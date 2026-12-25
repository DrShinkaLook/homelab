# Verification

> How this doc set was checked on Dec 25, 2026, and what is still unproven. No private data in this file.

> **Truth status:** `VERIFIED` confirmed by the owner or by output from the machine · `MEASURED` a real number from this lab · `UNVERIFIED` not checked yet · `PROPOSED` an idea, not agreed · `REJECTED` ruled out or deferred, with the reason · ❓ unknown

## Pass 1: does it cover what the owner wants?
| # | Intent, in plain words | Where | Covered? |
|---|---|---|---|
| 1 | My own Jarvis at home: a fast mode, a deep mode, later web, tools, memory and voice. No paid AI services | [JARVIS_STACK](JARVIS_STACK.md) | ✅ Designed. Fast and deep models run today; tools, memory and voice are Phase 5 |
| 2 | Run Qwen4 myself, and find out if my GPUs can team up | [ARCHITECTURE](ARCHITECTURE.md), Path A and Path B | ✅ Running. Pooling planned, not tested |
| 3 | Is my hardware too weak? | [ARCHITECTURE](ARCHITECTURE.md), speed table | ✅ **No.** 21.4 tok/s `MEASURED` |
| 4 | Why doesn't splitting a model make it faster or smarter? | [ARCHITECTURE](ARCHITECTURE.md#does-splitting-a-model-across-pcs-make-it-faster-or-smarter) | ✅ |
| 5 | Can Obsidian make it smarter? | [JARVIS_STACK](JARVIS_STACK.md#can-obsidian-make-it-smarter) | ✅ No. It gives it notes to look up |
| 6 | Full steps with exact commands | [RUNBOOK_qwen4_node](RUNBOOK_qwen4_node.md), [RUNBOOKS](RUNBOOKS.md) | ✅ Qwen4 and LiteLLM. Jarvis install is documented but parked |
| 7 | Ambitious projects worth a resume | [FAANG_UPGRADES](FAANG_UPGRADES.md), [MASTER_ROADMAP](MASTER_ROADMAP.md) Phase 4-5 | ✅ |
| 8 | One honest source of truth, safe for GitHub | This file, [CONTRADICTIONS](CONTRADICTIONS.md), [QUESTIONS](QUESTIONS.md) | ✅ |

## Pass 2: hard rules
| Rule | Result | Evidence |
|---|---|---|
| No private data in GitHub files | **PASS** | Pattern scan of `docs/`, `logs/`, README and ROADMAP for IPs, MACs, known hostnames, usernames and places: clean. Images were **not** scanned; look at them yourself |
| No invented facts about real machines | **PASS** | Unknowns are labeled and listed in QUESTIONS |
| No installing spare RAM until it's confirmed registered ECC | **PASS** | FLEET, MASTER_ROADMAP, ARCHITECTURE, RUNBOOK_qwen4_node |
| No pooling over Wi-Fi, no 2060 in the pool, uncensored ≠ zero refusals | **PASS** | ARCHITECTURE, ADR-003, RUNBOOK_qwen4_node |
| No k3s or GPU passthrough on an 8GB node | **PASS** | MASTER_ROADMAP Phase 4 |
| Proxmox question not silently resolved | **PASS** | ADR-005 says which half is answered, by what evidence, and which half is open |
| Agents and bots are Phase 5 | **PASS** | MASTER_ROADMAP, JARVIS_STACK, ADR-004 |
| Designed for machines being off | **PASS** | SLO service window, catch-up timer. Pi-hole is flagged as the one exception |
| Two principles kept word for word | **PASS** | MASTER_ROADMAP, Guiding principles |
| Fleet details kept | **PASS** | FLEET |
| Restore test has one command per line, with purpose and undo | **PASS** | RUNBOOKS. Items #2-5 are described in the roadmap; #2's firewall rule already had commands in FAANG_UPGRADES and keeps them |
| Legend in every file with labels | **PASS** | ADR-004 and CHANGELOG use no labels |
| Every proposal has cost, benefit, risk, dependency and a call | **PASS** | FLEET P1-P13, ARCHITECTURE Path B, JARVIS_STACK notes search, ADR-006 |
| Every hardware claim labeled | **PARTIAL** | Labels are in `docs/`. The README and day logs are history and aren't labeled |

## Pass 3: contradictions
Numbers compared by script across all files:

| Value | Same everywhere? |
|---|---|
| Qwen4 Q4_K_M: 21.4 tok/s, 16K context, 32GB RAM | ✅ |
| Q4_K_M does not fit at 16GB; IQ3_XXS there | ✅ in every file that mentions Qwen4 on a P510 |
| IQ4_XS: 20.5 GB + 11.5 GB engram | ✅ |
| Off-site copy: ~$0.15/month for 29GB | ✅ |
| P520 #2 power supply: $80-120 *est.* | ✅ |

**Found and resolved in this pass:** 10 places where the brief didn't match evidence, listed in [CONTRADICTIONS, section G](CONTRADICTIONS.md#g-where-the-dec-25-brief-didnt-match-reality). The three that change what you do:
1. The database **is** in the nightly copy. The blocker is now the restore test.
2. A new 4TB drive costs $160-250, not $70-80. Backblaze B2 is about $0.15/month (since `REJECTED` for now: no income).
3. The brief had P510 #1 as both the next Qwen4 node and not an AI node. The Gaming PC stays the host.

**Resolved since:** the README's hardware, running and roadmap sections were refreshed on Dec 25. The picture of the lab map still dates from Dec 11.

## What was tested, and what wasn't
| Tested | On what |
|---|---|
| Qwen4 speed | The real Gaming PC `MEASURED` |
| Backup job, timer, dashboard service | The real machines, from pasted output `VERIFIED` |
| Restore test: SQL and checksum steps | A dummy library with a damaged and a missing photo. Both caught |
| LiteLLM config | Stand-in model servers |
| Alert rules, Restic scripts, marketplace script | Dummy data |
| Firewall rule | Syntax only |
| Wall screen | A real Prometheus with one machine on, one off, and with Prometheus down. Not on the real screen |
| Links between docs | All resolve |

**Never run:** the restore test on real data, the firewall rule on the real box, the Ansible playbook, Stage 2, Path B, the optional tuning flags, notes search, jarvis-harness.

## Every PROPOSED item
| Item | Cost | Benefit | Risk |
|---|---|---|---|
| P2 Spare 2TB in a dock at a relative's | $20-35 *est.* | Offline copy | Goes stale |
| P3 New 4TB drive | $160-250 | Same as P2 | Breaks the budget |
| P4 16GB registered RAM | $55-110 | Qwen4 on P510 #1 | Lower quality than today |
| P5 UPS | $60-100 *est.* | Protects the photo database | Battery ages |
| P6 Managed switch | $30-120 *est.* | VLANs | Can cut the network |
| P7 Beelink dashboard | $0 | Always visible | One more box |
| P8 R330 second copy | $0 | Copy in a different PC | Same house |
| P9 Smart plug | $10-20 *est.* | Real power numbers | Cutting power live |
| P10 P520 #2 power supply | $80-120 *est.* | Clean AI node | Most of the budget |
| P11 2.5GbE | $80-150 *est.* | Little | Wasted money |
| P12 Another GPU | $150+ *est.* | None now | Wasted money |
| P13 Copy on a second PC | $0 | Survives the Immich PC dying | Same house unless P510 #2 is elsewhere |
| Immich ML on P510 #1's GPU | $0 | Faster face and search jobs | Driver work on the photo box |
| Path B, three-card pool | $0 | Maybe faster | Takes Jellyfin and Immich boxes with it |
| Notes search | $0 | Answers from your notes | Bad notes, wrong answers |

## Every UNVERIFIED item
Each has its command or question in [QUESTIONS.md](QUESTIONS.md): spare RAM type (Q1) · P510 #1's GPU idle (Q2) · Tailscale 2FA (Q3) · restore (Q4) · both disks identical (Q5) · dump hour (Q6) · IPv6 inbound (Q7) · Minecraft tunnel (Q8) · handoff file in git (Q9) · both models through LiteLLM (Q10) · router DNS (Q11) · P510 #2 (Q12) · switch type (Q13) · R630's 64GB (Q14) · timer catch-up (leave the box off over one backup hour, then `systemctl list-timers photos-backup.timer`)

## What changed and why
See [CHANGELOG.md](CHANGELOG.md), Dec 25.

## Files that needed no change
| File | Why |
|---|---|
| ROADMAP.md | Already marked superseded |
| logs/day-04.md, day-06.md | Corrected in the last pass |
| logs/day-01, 02, 03, 05 | History. Later facts go in CONTRADICTIONS |
