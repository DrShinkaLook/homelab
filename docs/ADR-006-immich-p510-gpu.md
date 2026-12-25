# ADR-006: Photos vs AI on the Immich P510

> **Truth status:** `VERIFIED` confirmed by the owner or by output from the machine · `MEASURED` a real number from this lab · `UNVERIFIED` not checked yet · `PROPOSED` an idea, not agreed · `REJECTED` ruled out or deferred, with the reason · ❓ unknown

**Status:** **Accepted**, Dec 25, 2026. The owner said yes to option A.
**Date:** 2026-12-25 (replaces the Dec 24 version)

## Context
P510 #1 has a 3060 Ti `VERIFIED`, 8GB RAM, and the family's photos. Immich's stock setup leaves GPU use off, so the card is probably idle `UNVERIFIED`. Qwen4 already runs on the Gaming PC at 21.4 tok/s `MEASURED`.

| Option | Needs | Good | Bad |
|---|---|---|---|
| **A. Leave it. Gaming PC stays the AI host** | Nothing | Works today, best quality (Q4_K_M) | Can't game and run Qwen4 together |
| B. Qwen4 on P510 #1 at 16GB | Registered ECC RAM | Frees the Gaming PC's card | Drops to **IQ3_XXS** (Q4_K_M does not fit at 16GB). ~9GB for the model beside Immich; if memory runs out Linux may kill the photo database |
| C. Same at 32GB | More RAM, over budget | Room for both, Q4_K_M | Every AI reboot takes photos down |
| D. Move the card to P520 #2 | PSU + RAM | Photos and AI fully separate | $80-120 *est.* for the PSU alone. Deferred |

## Decision
**A.** The machines are off when unused, so "always-on AI" isn't a goal, and moving Qwen4 to a 16GB box today would make it *worse*.

If the owner later wants the Gaming PC's card back, the order is: RAM label check → B on P510 #1 as a deliberate photos-vs-AI choice, or D once money allows.

**Use for the idle card meanwhile:** Immich's own face and search jobs, or batch embeddings. Both serve the box's current purpose.

## Consequences
- The two-stage plan in [ADR-001](ADR-001-path-a-vs-path-b.md) stays documented, but Stage 2 is optional.
- Never pull the card without a cheap replacement. These Xeons have no built-in graphics, so the box loses its screen, which is the way in if SSH breaks.
