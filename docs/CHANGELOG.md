# Changelog

Docs only. Build progress goes in `logs/`. No IPs, hostnames, usernames, passwords or keys.

## 2026-12-24: RAM upgrade path, two-stage Path A, security fixes

**Security (done first)**
- `logs/day-04.md`: username removed (line 20), plus two service-account names and a hostname.
- `khd-homelab-handoff.md` excluded from the repo: it contains real IPs and a password.
- `logs/day-06.md`: "port audit clean" claim replaced with the correct UFW/Docker line.
- Minecraft public-tunnel and IPv6-untested notes added to CONTRADICTIONS #16, FLEET and the roadmap's security section.
- "Skip UFW on LAN-only machines" marked SUPERSEDED by the Ansible baseline.
- `ROADMAP.md`: two hostnames removed.

**Hardware**
- RAM confirmed: all four ThinkStations are 8GB, with an 8GB → 16GB upgrade path and spare RAM on hand.
- Path A unblocked in two stages: Gaming PC tonight, upgraded ThinkStation after.
- P510/P520 roles updated, Qwen4 candidate flags added, RAM-matching checklist added.

**CONTRADICTIONS section D applied**
- spellbreak repo for IQ3_XXS/IQ2_XXS, dealignai name, Abiray ❓, `--device` flag, DeepSeek 32B re-evaluated, ext4 not ZFS, tok/s labelled as two reports.
- #2 updated, #3 resolved, #33 added.

**Found while testing**
- LiteLLM config fixed: current versions won't start without a master key.
- `--no-mmap` no longer exists in llama.cpp.
- Q4_K_M at 16GB rejected (#34). No ThinkStation is a clean Qwen4 host today (#35).

**File by file**
| File | Result |
|---|---|
| MASTER_ROADMAP.md | Updated |
| FLEET.md | Updated |
| ARCHITECTURE.md | Updated |
| RUNBOOK_qwen4_node.md | Restructured into Stage 1 / Stage 2, "which box" added |
| RUNBOOKS.md | Immich note, router keys |
| JARVIS_STACK.md | Two-stage role split, DeepSeek re-check, key handling |
| FAANG_UPGRADES.md | RAM section, ext4/Restic, UFW baseline |
| CONTRADICTIONS.md | Updated, #33-40 added |
| ADR-001 | Two stages |
| ADR-002 | Reviewed at 16GB. Decision unchanged |
| ADR-003 | Reviewed. Decision unchanged, RPC more viable |
| ADR-004 | Reviewed. No change needed |
| ADR-005 | Still open |
| ROADMAP.md | Marked superseded |
| logs/day-04.md, day-06.md | Corrected |
| README.md | **Not changed.** Still out of date on Immich, P510 roles, OWC and the log index (CONTRADICTIONS #7, #9, #11, #12, #14) |
| logs/day-01, 02, 03, 05 | No change needed. Day 5's "16GB box + GPU" stays as history (#3) |

## 2026-12-25 (night): two decisions, new wall screen
- **Accepted:** ADR-006. The Gaming PC stays the Qwen4 host, P510 #1's card stays with the photos.
- **Rejected for now:** Backblaze B2 (no income yet). FLEET P13 added: a free copy on a second PC.
- **Added:** `dashboard/wall.html`, the new wall screen, and `logs/day-07.md`.
- **Renamed:** the dashboard is now "cold aisle" everywhere.
- **README:** hardware roles, running list, roadmap and log index brought up to date.

## 2026-12-25: Qwen4 measured, truth labels, review findings
**Added**
- Truth-status labels and a legend in every file that uses them.
- `VERIFICATION.md` and `QUESTIONS.md`.
- Roadmap: 3 preflight checks, the 5 things with reason, time and cost.
- Restore test: 11 steps, database plus every photo's checksum, tested on dummy data.
- FLEET: PROPOSED FLEET ADDITIONS with cost, benefit, risk and a call on each.
- FAANG_UPGRADES: best value, skip list, "every resume claim needs evidence", Pi-hole catch.
- ARCHITECTURE: why splitting a model isn't faster or smarter; three-card Path B plan.
- JARVIS_STACK: Fast/Deep/Uncensored table; Obsidian and notes-search design.
- RUNBOOK_qwen4_node: refusal test prompts, optional tuning flags. RUNBOOKS: dashboard screen, inline LiteLLM config.
- CONTRADICTIONS #41-64: the 14 review findings, and where the brief didn't match reality.
- README: docs index.

**Changed**
- Qwen4 on the Gaming PC: 21.4 tok/s measured. Moving it to P510 #1 is now optional, with IQ3_XXS (Q4_K_M does not fit at 16GB).
- ADR-001, 002, 003 updated. ADR-004: no change needed, agents parked until Phase 5. ADR-005: Proxmox confirmed running, capable host still open. ADR-006: now recommends leaving the card with the photos.
- Agents and the Marketplace MVP moved to Phase 5.
- Cron replaced by a catch-up timer. Database confirmed inside the nightly copy.
- Options recorded: R330 as a second local copy, Beelink as an always-on dashboard.

**Corrected**
- RAM label: the type is the first letter after the dash, not the last letter.
- Drive and RAM prices. Abiray repo exists after all.
- Removed a timezone hint from a config comment.

## 2026-12-24: GPU location confirmed
- The ThinkStation 3060 Ti is in the Immich P510. CONTRADICTIONS #2 resolved.
- ADR-006 added: photos vs AI, proposed answer is P520 #2 after its PSU fix.
- RAM install on hold until the spare sticks are confirmed registered ECC. Label-reading instructions corrected.
- P510 #2 marked unaccounted for.

## 2026-12-24: First consolidated doc set
- README, ROADMAP and the Qwen4 guide merged into one set, with ADRs, runbooks and CONTRADICTIONS.
