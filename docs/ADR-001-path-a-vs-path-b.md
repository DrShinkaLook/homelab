# ADR-001: Single-node Qwen4 + router (Path A) vs pooled GPUs (Path B)

> **Truth status:** `VERIFIED` confirmed by the owner or by output from the machine · `MEASURED` a real number from this lab · `UNVERIFIED` not checked yet · `PROPOSED` an idea, not agreed · `REJECTED` ruled out or deferred, with the reason · ❓ unknown

**Status:** Accepted. **Stage 1 is running** at 21.4 tok/s `MEASURED`. Stage 2 is optional, gated on the RAM label and [ADR-006](ADR-006-immich-p510-gpu.md).
**Date:** 2026-12-24 (revised Dec 25: Stage 1 measured)

## Context
Three RTX 3060 Ti 8GB and one RTX 2060 6GB sit in three machines. The tempting idea is to pool them into one big GPU. Qwen4-35B-A3B is a mixture-of-experts model with ~3B active parameters per token, so it doesn't need that: hot layers sit in 8GB VRAM and experts sit in system RAM.

## Decision
**Path A.** Run Qwen4 on one wired 3060 Ti node: the Gaming PC first, then an upgraded P510 or P520. LiteLLM on the Gaming PC routes every request. The other GPUs run smaller models.

**Path B** (llama.cpp RPC with `--tensor-split`, wired only) stays optional.

> "Start with Path A tonight. Only move to Path B after Path A is working and you have a concrete reason (128K+ context, more expert capacity)."

## The two stages
| Stage | Node | Status |
|---|---|---|
| **1** | Gaming PC (3060 Ti + 32GB): Qwen4 Q4_K_M + LiteLLM + 7B on the 2060 | ✅ Running `MEASURED` |
| **2** | P510 #1 at 16GB: Qwen4 **IQ3_XXS** (Q4_K_M does not fit at 16GB). Gaming PC keeps LiteLLM and the 2060 | `PROPOSED`. Label must read R, then 16GB, then a yes on ADR-006 |

**Path B:** pooling three wired 3060 Tis is a `PROPOSED` Phase 5 experiment ([plan](ARCHITECTURE.md#path-b-three-wired-3060-tis-proposed)). It gets more practical with two 16GB ThinkStations. Still wired only, still no 2060, and only after the single-node setup is stable.

## Consequences
- One node fails without taking the others down; the router falls back to a small model.
- System RAM, not VRAM, is now the limiting spec.
- The ThinkStation 3060 Ti is in the Immich P510, so photos vs AI is an explicit decision: [ADR-006](ADR-006-immich-p510-gpu.md).
- During Stage 1, gaming and Qwen4 can't run at the same time.
- Mixed cards never share one model. The 2060 is always on its own workload.

## Revisit when
Stage 2 is stable and a real task needs 128K+ context, or a 24GB card joins the fleet (which makes Path B pointless).
