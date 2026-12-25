# ADR-002: Qwen4-35B-A3B vs Qwen 3.8 27B Abliterated

> **Truth status:** `VERIFIED` confirmed by the owner or by output from the machine · `MEASURED` a real number from this lab · `UNVERIFIED` not checked yet · `PROPOSED` an idea, not agreed · `REJECTED` ruled out or deferred, with the reason · ❓ unknown

**Status:** Accepted
**Date:** 2026-12-24

## Context
The heavy model has to run on 8GB VRAM plus system RAM, and be available in an uncensored variant.

| | Qwen4-35B-A3B (abliterated) | Qwen 3.8 27B Abliterated |
|---|---|---|
| Type | MoE, ~3B active | Dense, all 27B active |
| Size at Q4_K_M | ~35 GB file, ~24 GB active | ~17 GB |
| On 8GB VRAM | Experts to RAM, stays fast | Over half the layers run on CPU, slow |
| Speed here | **21.4 tok/s** `MEASURED` | Low single digits to ~10 (estimate); the owner found it too slow |
| Context, vision | ~1M, images and video | Smaller |
| Refusals | 0.6-4.1% on benthecarman's card | 100/100 harmful prompts answered (File 3) |
| Quality cost | MMLU 68.8→68.4 on that card | LiveCodeBench 92→91 (File 3) |

The 27B has already been tried on the Gaming PC through Ollama and was too slow to enjoy, even across two GPUs.

## Decision
**Qwen4-35B-A3B abliterated.** Keep the 27B as the "uncensored Jarvis voice" fallback if Qwen4 doesn't fit comfortably.

## Re-check at 16GB RAM (2026-12-24)
**The decision stays.** The 16GB case is calculated, not measured. Q4_K_M of Qwen4 does not fit at 16GB either.

| At 16GB RAM + 8GB VRAM | Qwen4 IQ3_XXS | Qwen 3.8 27B Q4_K_M |
|---|---|---|
| Live size | ~15 GiB | ~17GB |
| Fits? | Yes, tight | Yes, tighter |
| Work per token | ~3B params | All 27B, over half of it on the CPU |

16GB would let the 27B load on a ThinkStation, but doesn't make it fast: a dense model reads every weight for every token. Qwen4 is still the better fit. The 27B stays the fallback, and its natural home is the Gaming PC.

## Consequences
- Needs 16GB RAM minimum and 32GB for Q4_K_M, where the 27B needs less total memory.
- Needs a recent llama.cpp (b12986+).
- "Uncensored" means less filtered than base, not zero refusals. Test with your own prompts.
- An uncensored model won't push back on a bad instruction, so it never gets shell access or sends messages by itself. The router and tool approvals handle that ([JARVIS_STACK.md](JARVIS_STACK.md)).

## Revisit when
A 24GB card arrives (the 27B then fits entirely in VRAM), or Alibaba ships a dense Qwen4.
