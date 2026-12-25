# ADR-003: llama.cpp RPC vs vLLM tensor parallel

> **Truth status:** `VERIFIED` confirmed by the owner or by output from the machine · `MEASURED` a real number from this lab · `UNVERIFIED` not checked yet · `PROPOSED` an idea, not agreed · `REJECTED` ruled out or deferred, with the reason · ❓ unknown

**Status:** Accepted (applies only if Path B is ever used)
**Date:** 2026-12-24

## Context
If one node isn't enough, the model has to be split across machines over the home network.

| | llama.cpp RPC | vLLM tensor parallel | exo |
|---|---|---|---|
| Split style | Layers, in sequence | Every layer, in parallel | Layers |
| Network traffic | Low, once per stage | High, all-reduce on every layer | Low |
| CPU/RAM expert offload | Yes | Not its strength | No |
| GGUF quants | Yes | Limited | Limited |
| Mixed GPUs | Tolerates, with `--device` | Wants identical cards | n/a |
| Linux + NVIDIA | Works | Works | CPU by default, not a stable option |

A six-GPU 3060 Ti benchmark cited in File 3 found vLLM tensor parallel can *reduce* throughput on small models because of all-reduce overhead. For a 35B MoE it's workload-dependent.

## Decision
**llama.cpp RPC.** It's the only one that combines GGUF quants, RAM offload and gigabit Ethernet.

**After the RAM upgrade:** two 16GB nodes make RPC more viable, because more experts fit in RAM on each side. It doesn't change the pick:
- **exo is not stable for NVIDIA** (Linux GPU support is CPU-by-default). Not recommended.
- **vLLM TP can degrade throughput for small models** (six-GPU 3060 Ti benchmark).
- **llama.cpp RPC is the homelab-appropriate choice.**

No box has 16GB yet, and P520 #1's card belongs to Jellyfin, so this stays an off-hours experiment (`PROPOSED`, Phase 5).

## Consequences
- **A capacity trick, not a speed trick.** Each token visits every machine in turn, so delay and the slowest node set the pace. If the model fits one GPU, splitting makes it slower.
- Exception worth testing: today Qwen4 runs mostly from system RAM. Three GPUs *might* beat that. Unknown until measured.
- Doesn't make the model smarter.
- Same build on every node. Version mismatch is the most common silent failure.
- No authentication, and upstream calls it a proof of concept. Tailscale-only, one allowed peer.
- Wired only. Never Wi-Fi, never over the internet. Never the 2060 with a 3060 Ti.

## Revisit when
Two identical 16GB+ cards sit in **one** machine. Then vLLM is worth benchmarking.
