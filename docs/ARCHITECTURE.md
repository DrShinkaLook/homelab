# Local AI Architecture

> **Truth status:** `VERIFIED` confirmed by the owner or by output from the machine · `MEASURED` a real number from this lab · `UNVERIFIED` not checked yet · `PROPOSED` an idea, not agreed · `REJECTED` ruled out or deferred, with the reason · ❓ unknown

> No IPs, hostnames, usernames, passwords or keys. `100.x.y.z` = the Qwen4 node's Tailscale IP.

## Summary
- **Path A (daily):** Qwen4-35B-A3B on **one** machine, with LiteLLM as the single OpenAI-compatible address. Other GPUs run smaller models.
- **Path B (experiment):** split Qwen4 across **wired** machines with llama.cpp RPC. `PROPOSED`
- **Decision rule:** "Start with Path A tonight. Only move to Path B after Path A is working and you have a concrete reason (128K+ context, more expert capacity)."

## Path A in two stages
| | Stage 1: now | Stage 2: optional |
|---|---|---|
| Status | ✅ Running `MEASURED` | `PROPOSED`, gated on the RAM label **and** [ADR-006](ADR-006-immich-p510-gpu.md) |
| Qwen4 runs on | Gaming PC: 3060 Ti + 32GB DDR5 | P510 #1: 3060 Ti + 16GB |
| Quant | **Q4_K_M** | **IQ3_XXS**. Q4_K_M does not fit at 16GB |
| Speed | 21.4 tok/s at 16K context | Not measured |
| LiteLLM router | Gaming PC | Stays on the Gaming PC |
| 7B router model | Gaming PC's 2060 | Stays on the 2060 |
| Gaming PC's 3060 Ti | Busy while Qwen4 is loaded | Free for Flux/SDXL, a second heavy model, games |
| Trade-off | Can't game and run Qwen4 together | **Lower quality**, and it shares a box with the photos |

**The Gaming PC is the right AI host.** The machines are off when unused, so "always-on AI" isn't a goal, and Stage 2 costs quality. It only makes sense if you want the Gaming PC's card back.

## Which ThinkStation gets the RAM?
It has to pass all four.

| Box | (a) Has a 3060 Ti | (b) Not Jellyfin's transcoder | (c) Healthy PSU | (d) RAM is registered ECC | Verdict |
|---|:-:|:-:|:-:|:-:|---|
| P510 #1 (Immich) | ✅ | ✅ | ✅ | ❓ | **The only candidate.** Needs a deliberate photos-vs-AI yes |
| P510 #2 | ❌ | ✅ | ❓ | ❓ | No card |
| P520 #1 | ✅ | ❌ | ✅ | ❓ | No |
| P520 #2 | ❌ | ✅ | ❌ | ❓ | No |

**Don't install any RAM until the [label check](FLEET.md#before-you-move-any-ram) says registered (R).**

## The model
| | Qwen4-35B-A3B |
|---|---|
| Type | 35B-param MoE, ~3B active params/token |
| On disk | ~33 GiB (~35 GB) at Q4_K_M |
| Engram table | ~20B-value n-gram table, streamable from NVMe |
| Context | up to ~1M tokens |
| Input | text, images, video |
| Thinking | xhigh / high / low / off |
| Uncensored? | No. Needs an abliterated variant |

**Speed on 8GB + 32GB RAM**
| Figure | Source | Status |
|---|---|---|
| ~55 tok/s decode, ~1,100 tok/s prefill (3060 Ti, Q4_K_M, CPU experts) | Report 1: 3060 Ti guide quoted in File 3 | ❓ guide not located, **not confirmed** |
| **21.4 tok/s decode, 16K context (3060 Ti, Q4_K_M, `--n-cpu-moe 36`)** | **This lab, Dec 25** | `MEASURED` |
| ~40 tok/s (RTX 2070 Super 8GB, IQ4_XS, 32K) | [user report](https://pasqualepillitteri.it/en/news/39173/qwen4-35b-a3b-local-speed-vram-pc-mac) | Closest match to this hardware |
| 24.8 tok/s with all experts in DDR4-2133 (RTX 3060 12GB, Q4_K_M), 403 tok/s prefill | [InsiderLLM](https://insiderllm.com/guides/qwen-4-35b-a3b-rtx-3090-3060/) | Measured |

Plan on **21**. The 55 and 25-40 figures are other people's reports. `--n-cpu-moe 34` measured 21.6, no real difference, so 36 stays (more free VRAM). The SLO is set at 15.

## Quant table
| Quant | Download | In-memory/active | Best for |
|---|---|---|---|
| UD-IQ2_XXS | ~23.4 GB | ~11.9 GB | Tight VRAM, accept quality loss |
| UD-IQ3_XXS / IQ3_XXS | ~25–28 GB | ~15–17 GB | Compromise |
| UD-IQ4_XS | ~32.0 GB | ~20.5 GB | 24GB-class target; may spill to RAM on 8GB |
| Q4_K_XL / Q4_K_M | ~36–37 GB | ~24–25 GB | Best quality on 8GB+32GB RAM with offload |
| Q8_0 / Q8_K_XL | ~60 GB | ~40 GB | 48GB+ VRAM only |

"In-memory" is VRAM **plus** system RAM with the engram table left on disk. Also seen: **IQ2_M** ~15.3 GB and **IQ1_S** ~9.7 GB in memory, both lower quality. Every size needs another ~11.5 GB of disk for the engram table.

**Which quant for how much RAM** (estimates: active size minus ~6.5GB on the GPU, plus ~3GB for the OS)
| Node RAM | Use | Verdict |
|---|---|---|
| 8GB | none | Don't. Run a 7-8B on the GPU instead |
| 16GB | IQ3_XXS, or IQ2_XXS if RAM is tight | P510 #1 if Stage 2 happens. Tight beside Immich |
| 24GB | IQ3_XXS, maybe IQ4_XS | OK |
| 32GB | Q4_K_M | **The sweet spot.** The Gaming PC today |

Q4_K_M at 16GB + a 3060 Ti doesn't fit: it needs ~21-22 GiB live and about 21 is available after the OS. (Calculated, not tested. CONTRADICTIONS #34.)

## Uncensored variants
"Uncensored" = less filtered than base, not magically zero refusal. Test with your own prompts.

| Repo | Notes |
|---|---|
| `Me-Daniel/Qwen4-35B-A3B-abliterated-GGUF` | IQ4_XS: 20.5 GB model + 11.5 GB engram in two files. The clearest sizing for a 24GB pool. Its own test on 124 harmful prompts, hand-checked: **0 refusals with thinking on, 6 with thinking off** (the original refused 120-123) |
| `spellbreak/Qwen4-35B-A3B-uncensored-GGUF` | v2. **This is the repo with IQ3_XXS (25.7 GiB) and IQ2_XXS (22.1 GiB).** File 3 credited these to benthecarman |
| `benthecarman/Qwen4-35B-A3B-uncensored-GGUF` | **What this lab runs.** Smallest file is IQ4_XS (32.6 GB); Q4_K_M is 35 GB. Card reports 0.6-4.1% refusals depending on thinking level. A LoRA ships in the separate non-GGUF repo |
| `dealignai/Qwen4-35B-A3B-UNCENSORED-GGUF` | IQ2_XXS, Q4_K_M, Q6_K, Q8_0, swappable engram files. File 3 calls it `...-ABLITERATED-GGUF`; only this name was found |
| `Abiray/Qwen4-35B-A3B-Uncensored-abliterated-i1-GGUF` | Found on a second look: IQ3_M 27.7 GB, IQ4_XS 31 GB, Q4_K_M 36 GB |
| Qwen 3.8 27B Abliterated, Q4_K_M ~17GB | Fallback "uncensored Jarvis voice". File 3 figures: 100/100 harmful prompts answered, LiveCodeBench 92→91. Dense, so slow on 8GB ([ADR-002](ADR-002-qwen4-vs-qwen38-27b.md)) |

**Avoid Ollama's default `qwen4` tag** for this card: it's a ~37GB build made for bigger GPUs. llama.cpp with a GGUF is what works here.

## Role split
| Role | Model | Machine/GPU | Notes |
|---|---|---|---|
| Qwen4 heavy / uncensored chat, **Stage 1** | Qwen4-35B-A3B abliterated, Q4_K_M | Gaming PC · 3060 Ti 8GB + 32GB | Running `MEASURED` |
| Qwen4 heavy / uncensored chat, **Stage 2** | Qwen4-35B-A3B abliterated, **IQ3_XXS** | P510 #1 · 3060 Ti 8GB + 16GB | Optional, `PROPOSED` |
| Fast router / tool-caller / quick chat | 7B–8B class | Gaming PC · 2060 6GB | Do not tensor-parallel with 3060 Ti |
| Second heavy / batch reasoning | DeepSeek-R1 14B/32B or another Qwen4 quant | Other 3060 Ti node | Batch/overnight; not live chat |
| Embeddings / RAG / web search indexing | nomic-embed-text | CPU | No GPU needed |

Constraints the table doesn't show:
- **The P520's 3060 Ti is Jellyfin's transcoder.** A batch model there competes for VRAM. Run it only in a window when nobody is watching.
- **DeepSeek-R1 32B (~20GB at Q4):** impossible at 8GB, loads barely at 16GB for overnight batch, fits properly on the Gaming PC (32GB) once Stage 2 frees its 3060 Ti. 14B stays the practical ceiling on a ThinkStation.

## Router layout
```
   jarvis-harness      Open WebUI       scripts / agents
         │                 │                   │
         └─────────────────┼───────────────────┘
                           ▼
          ┌───────────────────────────────────┐
          │ LiteLLM  ·  Gaming PC             │
          │ http://127.0.0.1:4000/v1          │
          └───┬───────────────┬───────────┬───┘
   fast-router│     embeddings│           │qwen4-uncensored
              ▼               ▼           ▼
   ┌────────────────┐ ┌─────────────┐ ┌──────────────────────────┐
   │ Ollama         │ │ Ollama      │ │ llama-server             │
   │ 7B-8B · 2060   │ │ nomic · CPU │ │ Qwen4 · 3060 Ti + RAM    │
   │ :11434         │ │ :11434      │ │ S1: 127.0.0.1:8080       │
   │                │ │             │ │ S2: 100.x.y.z:8080       │
   └────────────────┘ └─────────────┘ └──────────────────────────┘
```

## Data flow: one Jarvis request
> Target design. **The agent and tool loop are Phase 5. Don't enable them now.**

```
You: "Is this truck a good deal? Draft a reply."
 1. jarvis-harness ──► LiteLLM ──► fast-router (7B, 2060)
 2. fast-router picks a tool ──► harness runs it ──► result back to fast-router
        ▲____________________ loop until done ____________________│
 3. fast-router: does this need depth?
        ├─ no  ──► answers directly
        └─ yes ──► LiteLLM ──► qwen4-uncensored (one call, no tools)
 4. Answer ──► harness ──► you (optional: Piper/Kokoro speaks it)
```
**Agent rule:** never let a reasoning model drive the tool loop. It spends its budget reasoning before and around the tool call, and causes model load/unload thrashing (tens of seconds per swap). A 7B-8B orchestrates; Qwen4 is called only when the router decides the task needs depth.

## LiteLLM setup
【Gaming PC · PowerShell】 one line at a time
```powershell
python --version
```
Needs 3.10-3.13. If it's missing: `winget install Python.Python.3.13`, then open a new window.
```powershell
python -m venv C:\litellm-venv
```
```powershell
C:\litellm-venv\Scripts\pip.exe install "litellm[proxy]!=1.82.7,!=1.82.8"
```
```powershell
C:\litellm-venv\Scripts\pip.exe freeze | Out-File -Encoding ascii C:\litellm-venv\requirements.lock
```
```powershell
ollama pull qwen2.5:7b-instruct; ollama pull nomic-embed-text
```
Versions 1.82.7 and 1.82.8 were [malicious releases that stole credentials](https://docs.litellm.ai/blog/security-update-march-2026) (March 2026). They're gone from PyPI; the exclusion and the lock file are cheap insurance.

Create the config with `notepad C:\litellm-venv\config.yaml`, paste this, save:
```yaml
model_list:
  - model_name: qwen4-uncensored
    litellm_params:
      model: openai/qwen4-uncensored
      api_base: http://127.0.0.1:8080/v1   # Stage 2: http://100.x.y.z:8080/v1
      api_key: os.environ/QWEN4_API_KEY
      timeout: 600

  - model_name: fast-router
    litellm_params:
      model: ollama_chat/qwen2.5:7b-instruct
      api_base: http://127.0.0.1:11434

  - model_name: embeddings
    litellm_params:
      model: ollama/nomic-embed-text
      api_base: http://127.0.0.1:11434

litellm_settings:
  drop_params: true
```
`ollama_chat/` instead of File 3's `ollama/` for the router: it uses Ollama's chat endpoint, which is the one that handles tool calls.

**Keys.** Current LiteLLM refuses to start without a master key. Generate one once, and it's saved for your Windows account:
```powershell
[Environment]::SetEnvironmentVariable("LITELLM_MASTER_KEY", "sk-" + [guid]::NewGuid().ToString("N") + [guid]::NewGuid().ToString("N"), "User")
```
```powershell
[Environment]::SetEnvironmentVariable("QWEN4_API_KEY", "local", "User"); [Environment]::SetEnvironmentVariable("PYTHONUTF8", "1", "User")
```
`local` is a dummy for Stage 1. In Stage 2 it becomes the real llama-server key. **Open a new PowerShell window**, then start the router and leave it open:
```powershell
C:\litellm-venv\Scripts\litellm.exe --config C:\litellm-venv\config.yaml --host 127.0.0.1 --port 4000
```
Verify from another new window:
```powershell
curl.exe -H "Authorization: Bearer $env:LITELLM_MASTER_KEY" http://127.0.0.1:4000/v1/models
```
It should list `qwen4-uncensored`, `fast-router` and `embeddings`.
Every client points to `http://127.0.0.1:4000/v1` and uses the master key as its API key.

**Keep Ollama on the 2060.** Start Qwen4 first. It fills the 3060 Ti, so Ollama picks the 2060. Check with `nvidia-smi`. If Ollama still lands on the 3060 Ti, quit it from the tray and start it pinned:
```powershell
$env:CUDA_VISIBLE_DEVICES = "<2060-UUID from nvidia-smi -L>"; ollama serve
```
Set that only in Ollama's own window. As a system-wide variable it would hide the 3060 Ti from llama-server too.

## Does splitting a model across PCs make it faster or smarter?
**Smarter: no.** Splitting changes where the weights sit, not what they are. A bigger model you couldn't otherwise load may be smarter. The splitting itself adds nothing.

**Faster: usually no.** A model writes one token at a time, and each token has to pass through every machine in order. While one works, the others wait. Every hop adds network delay, and the slowest machine sets the pace. It's a **capacity trick, not a speed trick**.

| Setup | Result |
|---|---|
| Model fits on one GPU | Splitting makes it slower |
| Model doesn't fit anywhere | Splitting makes it *possible* |
| **This lab:** runs on one PC, but mostly from system RAM | **Unknown.** Three GPUs could beat GPU + RAM, or the network could eat the gain. Only a test will tell |
| Over Wi-Fi | Not worth it. Delay and jitter hit every token |
| Over the internet | Worse than Wi-Fi |

## Path B: three wired 3060 Tis `PROPOSED`
| | |
|---|---|
| **Pool** | Gaming PC + P510 #1 + P520 #1 = 24GB VRAM. **Never the 2060** |
| **Model** | Me-Daniel abliterated **IQ4_XS** (20.5 GB, about 19.6 GB of it on the GPUs, engram on SSD). Q4_K_XL at 24.7 GB doesn't fit once context is added |
| **With only two cards** | 16GB: IQ2_M, or keep `--n-cpu-moe` |
| **Benefit** | Everything in VRAM instead of system RAM. Speed unknown |
| **Cost** | $0, and an evening |
| **Risk** | Takes Jellyfin's transcoder and the photo box while it runs. RPC has no password. Windows uses part of the Gaming PC's VRAM, so the fit is tight |
| **Depends on** | All three wired, same llama.cpp build on each, nobody streaming |
| **When** | Phase 5 experiment. Keep it only if it beats 21.4 tok/s |

It becomes more practical once two ThinkStations have 16GB. Still wired only, still no 2060.

**Rules and tool choice**
- Always pass `--device`, or the 2060 joins by itself.
- Version mismatch is the most common silent failure: same build on every node.
- exo is not stable for NVIDIA (its Linux GPU support is CPU-by-default).
- vLLM TP can degrade throughput for small models. vLLM/Ray is a learning project, not the daily base.
- llama.cpp RPC is the homelab-appropriate choice, and works on 1GbE wired.

Commands are in the [runbook](RUNBOOK_qwen4_node.md#path-b-rpc-optional). Reasoning is in [ADR-003](ADR-003-llamacpp-rpc-vs-vllm.md).
