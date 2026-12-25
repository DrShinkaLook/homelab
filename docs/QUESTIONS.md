# Questions for the Owner

> No IPs, usernames, passwords or keys in the answers you commit.

> **Truth status:** `VERIFIED` confirmed by the owner or by output from the machine · `MEASURED` a real number from this lab · `UNVERIFIED` not checked yet · `PROPOSED` an idea, not agreed · `REJECTED` ruled out or deferred, with the reason · ❓ unknown

## Already answered (Dec 24-25 output)
| Question | Answer | Evidence |
|---|---|---|
| Is the Immich database in the nightly copy? | **Yes** `VERIFIED` | Two dumps in the library's `backups` folder, and the job copies that whole tree. A restore is still **untested** |
| Does the nightly copy skip nights the box is off? | Cron did. It's now a systemd timer `VERIFIED` | Timer listed, old cron line commented out. Catch-up itself is still **unproven** |
| Which box is the Proxmox host? | OptiPlex #2 `VERIFIED` | Proxmox kernel and the running `apps` container |
| Which P510 has the 3060 Ti? | #1, the Immich box `VERIFIED` | Owner |
| Does the Gaming PC stay the Qwen4 host? | **Yes.** P510 #1's card stays with the photos | Owner, Dec 25. [ADR-006](ADR-006-immich-p510-gpu.md) accepted |
| Backblaze B2 for off-site photos? | **Not for now** `REJECTED` | Owner, Dec 25: no income yet. Free options: FLEET P2, P8, P13 |

## Phase 2 preflight: before anything else
| # | Question | Why it matters | How to check |
|---|---|---|---|
| Q1 | What does the spare RAM label say? | Wrong type won't boot | Read the first letter after the dash. Must be **R** |
| Q2 | Is P510 #1's 3060 Ti idle? | Decides if there's a free GPU | 【P510 #1 · SSH】 `nvidia-smi` during a face scan, and `grep -n hwaccel ~/immich-app/docker-compose.yml` (lines starting with `#` mean it's off) |
| Q3 | Is 2FA on for the account that signs in to Tailscale? | It's the one way in from outside | That account's security page |

## Phase 2
| # | Question | Why it matters | How to check |
|---|---|---|---|
| Q4 | Does the restore test pass? | Until then it's a copy, not a backup | [Restore test](RUNBOOKS.md#restore-test) |
| Q5 | Do both disks hold identical files? | The compare was started; its result hasn't been reported | 【P510 #1 · SSH】 `sudo rsync -acni /srv/photos/ /srv/photos-backup/` prints nothing |
| Q6 | Is Immich's database dump set to an hour the box is on? | At 2 AM it's skipped on nights it's off | Administration → Settings → Database Dump Settings |
| Q7 | Is IPv6 inbound open? | IPv6 has no NAT, so "no port-forward" doesn't cover it | Phone on cellular, Tailscale **off**: `http://[<box's 2xxx: address>]:2283` must fail |
| Q8 | Is Minecraft still on a public tunnel? | It's the one thing that may be public | Look for the tunnel program on OptiPlex #1 |
| Q9 | Was the handoff file ever pushed? | It has a password in it | `git log --all --full-history --oneline -- "*khd-homelab-handoff.md"` prints nothing |
| Q10 | Do both models answer through LiteLLM? | Finishes the router | [LiteLLM runbook](RUNBOOKS.md#litellm-router) |
| Q11 | Can your router hand out a different DNS server? | Decides how Pi-hole is set up | Router's DHCP settings page |

## Phase 3
| # | Question | Why it matters | How to check |
|---|---|---|---|
| Q12 | Where is P510 #2, and does it work? | If it lives in another house, it's a free off-site copy (FLEET P13) | `tailscale status`, then go look |
| Q13 | Is the live switch managed? | No VLANs without it, so no cameras | Model number on the label |

## Phase 4
| # | Question | Why it matters | How to check |
|---|---|---|---|
| Q14 | Does the R630 really have 64GB, and does it boot? | Biggest RAM in the fleet | Its boot screen, or `free -h` from a live USB |
| Q15 | Which box is the **capable** Proxmox host? | Blocks all of Phase 4 | Decide after Q14 |

## Yes or no: proposals
| # | Proposal | My recommendation | Needed by |
|---|---|---|---|
| Y1 | Copy the photos to a second PC you already own ([FLEET P13](FLEET.md#proposed-fleet-additions)) | **Yes**, it replaces Backblaze for $0 | Phase 2 |
| Y3 | Give P510 #1's idle 3060 Ti to Immich's face and search jobs | Yes, after the restore test | Phase 3 |
| Y4 | UPS for the Immich box | Yes, when there's money | Phase 3 |
| Y5 | Spare 2TB drive in a dock at a relative's | Yes, second layer | Phase 3 |
| Y6 | Beelink as an always-on dashboard | Only if you miss it when the Tower is off | Phase 3 |
| Y7 | R330 as a second local copy | Maybe, after checking its drives | Phase 3 |
| Y8 | Obsidian notes search | Later, and only if you actually use Obsidian | Phase 5 |
| Y9 | Test splitting Qwen4 across three PCs (Path B) | Later, as an experiment | Phase 5 |

All fleet proposals with costs and risks: [FLEET.md](FLEET.md#proposed-fleet-additions).
