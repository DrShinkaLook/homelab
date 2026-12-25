# ADR-005: Proxmox status

> **Truth status:** `VERIFIED` confirmed by the owner or by output from the machine · `MEASURED` a real number from this lab · `UNVERIFIED` not checked yet · `PROPOSED` an idea, not agreed · `REJECTED` ruled out or deferred, with the reason · ❓ unknown

**Status:** ⚠️ **OPEN.** First half answered (it exists), second half not (which box is capable). Phase 4 is gated on it.
**Date:** 2026-12-24

## Context
| Source | Claim |
|---|---|
| README, "Running Now" | "Proxmox VE hypervisor on the Tower (OptiPlex)" |
| Old roadmap, "Reality check" | "currently everything is bare-metal Docker" |

Both can't be the whole story:
- **(a)** the Tower/Proxmox setup was retired, or
- **(b)** it exists on a weak node, and Phase 4 needs a *capable* Proxmox host.

**Evidence**
| Log | Says |
|---|---|
| Day 2 | OptiPlex 5050 #2 (i5-6500, 8GB) wiped, Proxmox VE installed |
| Day 3 | `apps` container on it runs Homepage, Uptime Kuma, Prometheus, Grafana |
| Day 4 | `apps` container set to start on boot |
| Dec 25 | **Confirmed running:** Proxmox kernel, `apps` container up `VERIFIED` |

**So it's (b):** it exists, on a 4-core, 8GB box that can't host Phase 4.

## To close this
Verify the R630 (QUESTIONS Q14), then choose (Q15).

## If (b): which box is the capable host?
| Candidate | For | Against |
|---|---|---|
| **R630** | 64GB RAM per the Day 5 log `UNVERIFIED`, server hardware, already pencilled in for this | Loud, power-hungry, no GPU |
| P510 #1 / P520 #1 | Has a 3060 Ti | 8GB RAM; already running Immich / Jellyfin on bare metal |
| Tower | Already Proxmox | 4 cores, 8GB. Fine for one container, not for k3s |

**The catch:** the box with the RAM has no GPU, and the boxes with GPUs have no RAM. Unless a 3060 Ti moves into the R630 (check slot, power and clearance first), the realistic design is k3s VMs on the R630 plus a GPU node joining the cluster from bare metal, not GPU passthrough.

## Effect of the RAM upgrade
The RAM upgrade does not change the Proxmox question. The R630 (64GB `UNVERIFIED`) is still the only box that could host Proxmox with enough RAM for k3s + GPU workloads, but it has no GPU. GPU passthrough into k3s still needs G1 answered.

## Decision
None yet on the capable host. The R630 is deferred: loud, power-hungry, RAM unverified. OptiPlex #2 keeps its current job.

## Consequences of leaving it open
Phases 2 and 3 are unaffected. Terraform, k3s and everything after stay parked.
