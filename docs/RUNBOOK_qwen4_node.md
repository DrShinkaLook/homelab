# Runbook: Qwen4 node

> **Truth status:** `VERIFIED` confirmed by the owner or by output from the machine · `MEASURED` a real number from this lab · `UNVERIFIED` not checked yet · `PROPOSED` an idea, not agreed · `REJECTED` ruled out or deferred, with the reason · ❓ unknown

> No IPs, hostnames, usernames, passwords or keys. `100.x.y.z` = the ThinkStation's Tailscale IP. `100.a.b.c` = the Gaming PC's Tailscale IP.

| Stage | Where | Status |
|---|---|---|
| [1](#stage-1-gaming-pc) | Gaming PC: 3060 Ti + 32GB DDR5 | ✅ Running, **21.4 tok/s** at 16K context `MEASURED` |
| [2](#stage-2-p510-1-optional) | P510 #1: 3060 Ti + 16GB | `PROPOSED`. Needs both checks below and a yes on [ADR-006](ADR-006-immich-p510-gpu.md) |

## Preflight checks (before Stage 2 or Path B)
1. **RAM label:** first letter after the dash must be **R**. Otherwise don't install it. [How to read it](FLEET.md#before-you-move-any-ram)
2. **Is P510 #1's GPU idle?** Run `nvidia-smi` on it during an Immich face scan.
3. **2FA on the account that signs in to Tailscale.** It's the one door in.

## Hardware prerequisites
| | Minimum | Comfortable |
|---|---|---|
| RAM | 16GB | 32GB |
| GPU | RTX 3060 Ti 8GB (the 2060 doesn't qualify) | same |
| Disk | SSD, 40GB free | NVMe |
| Network | Wired. Never Wi-Fi | same |
| Power supply | Healthy (rules out P520 #2 until fixed) | same |

**Which quant**
| Node RAM | Quant | What to expect |
|---|---|---|
| 16GB | IQ3_XXS, or IQ2_XXS if it's tight | Most experts spill to RAM. Headless, nothing else on the box |
| 32GB | Q4_K_M | Comfortable |

Q4_K_M does **not** fit at 16GB: it needs ~21-22 GiB live, and 16GB RAM + ~7GB usable VRAM minus the OS leaves about 21. It would load, then crawl while paging from disk.

**DeepSeek-R1 on the same hardware**
| Node | Ceiling |
|---|---|
| 8GB RAM + 8GB VRAM | 14B (~9GB at Q4) |
| 16GB RAM + 8GB VRAM | 14B is still the practical ceiling. **32B (~20GB at Q4) now loads, barely**: headless, small context, overnight batch only |
| Gaming PC, 32GB + 8GB (free after Stage 2) | 32B fits properly. Still slow, since it's dense and over half runs on the CPU |

---

## Stage 1: Gaming PC
**Daily use:** double-click `C:\llama\start-qwen4.bat`, then `C:\llama\start-router.bat`. Chat at `http://127.0.0.1:8080`. Closing a window turns that part off.

Below is the full install, for rebuilding from scratch.

Windows 10, everything in PowerShell. Every command is one line on purpose: paste one, press Enter, wait.

**Window A: get the software** 【Gaming PC · PowerShell】
```powershell
nvidia-smi -L
```
Must list the 3060 Ti and the 2060.
```powershell
Get-PSDrive C | Select-Object Free
```
Needs 45GB+ free (the number is in bytes: 45000000000).
```powershell
mkdir C:\llama, C:\models\qwen4
```
```powershell
curl.exe -L -o C:\llama\llama.zip https://github.com/ggml-org/llama.cpp/releases/download/b13141/llama-b13141-bin-win-cuda-12.4-x64.zip
```
```powershell
curl.exe -L -o C:\llama\cudart.zip https://github.com/ggml-org/llama.cpp/releases/download/b13141/cudart-llama-bin-win-cuda-12.4-x64.zip
```
```powershell
Expand-Archive C:\llama\llama.zip C:\llama -Force; Expand-Archive C:\llama\cudart.zip C:\llama -Force
```
```powershell
C:\llama\llama-server.exe --list-devices
```
Note the name next to the 3060 Ti (likely `CUDA0`). Use that name below. **Never the 2060's.**

**Download the model (~35GB)**
```powershell
curl.exe -L -C - -o C:\models\qwen4\qwen4-q4km.gguf https://huggingface.co/benthecarman/Qwen4-35B-A3B-uncensored-GGUF/resolve/main/Qwen4-35B-A3B-uncensored-Q4_K_M.gguf
```
If it drops, run the same line again; `-C -` resumes.

**Start it** (close games and Chrome first)
```powershell
C:\llama\llama-server.exe -m C:\models\qwen4\qwen4-q4km.gguf --alias qwen4-uncensored --host 127.0.0.1 --port 8080 --device CUDA0 -c 16384 -ngl 99 --n-cpu-moe 36 --jinja --metrics
```
Leave this window open. When it says it's listening, open **http://127.0.0.1:8080** in a browser and chat.

**Stage 1a is done when** it answers and shows 15+ tok/s.

**Tune:** open a second window, run `nvidia-smi`. If the 3060 Ti has more than 1GB free, stop the server (Ctrl+C) and lower `--n-cpu-moe` by 2. Stop around 7GB used.

**Window B: the router.** Follow [LiteLLM setup](ARCHITECTURE.md#litellm-setup). In Stage 1 `api_base` is `http://127.0.0.1:8080/v1`.

**Stage 1 is done when** the test in [Verify](#verify) answers through port 4000.

No firewall change is needed here: both services listen on `127.0.0.1` only.

---

## Which box?
Run on **both P510s, including the Immich box**.

【P510 · SSH, or its own keyboard】
```bash
lspci | grep -i vga
nvidia-smi -L
free -h
```
【P510 #2, once found, if it still runs Windows · PowerShell】
```powershell
nvidia-smi -L
Get-CimInstance Win32_ComputerSystem | Select-Object TotalPhysicalMemory
```
`nvidia-smi: command not found` only means the driver isn't installed. Trust `lspci`.

| Result | Do |
|---|---|
| ✅ **Answered:** the 3060 Ti is in the **Immich** P510 | Photos vs AI: [ADR-006](ADR-006-immich-p510-gpu.md). Recommended: leave it there, keep Qwen4 on the Gaming PC |
| P520 #1 | ❌ It's Jellyfin's NVENC transcoder. Don't use it |
| P520 #2 | ❌ until the PSU is fixed. The PSU is deferred ([skip list](FAANG_UPGRADES.md#skip-list)) |

Moving a card: check the target has a free x16 slot and an 8-pin GPU power lead. **These Xeons have no built-in graphics**, so the box you take it from loses its monitor output. Put any cheap card in its place first, or you lose console access.

---

## Stage 2: P510 #1 (optional)
> **At 16GB use IQ3_XXS. Q4_K_M does not fit at 16GB.** Don't start until the preflight checks pass.

### 0. Preflight (stop if any line fails)
【ThinkStation · SSH】
```bash
nvidia-smi                 # lists the RTX 3060 Ti. If not: sudo ubuntu-drivers install && sudo reboot
free -h                    # 16GB or more. At 8GB, stop here
df -h ~                    # 40GB+ free
lsblk -d -o NAME,SIZE,ROTA # ROTA 0 = SSD. The model must sit on one
tailscale ip -4            # this is 100.x.y.z
```
【Gaming PC · PowerShell】
```powershell
tailscale status
```
If that isn't recognized, install Tailscale here first. `100.x` addresses only work from devices on the tailnet.

**Why SSD matters:** the engram table streams from disk. One [measured test](https://insiderllm.com/guides/qwen-4-35b-a3b-rtx-3090-3060/) dropped from 24.8 to 10.5 tok/s when the table moved from NVMe to a hard drive.

### 1. Build llama.cpp
【ThinkStation · SSH】
```bash
sudo apt update
sudo apt install -y build-essential cmake git libcurl4-openssl-dev nvidia-cuda-toolkit
cd ~
git clone https://github.com/ggml-org/llama.cpp
cd llama.cpp
git checkout b13141
cmake -B build -DGGML_CUDA=ON -DCMAKE_CUDA_ARCHITECTURES=86
cmake --build build --config Release -j$(nproc)
./build/bin/llama-cli --version
```
- `86` = Ampere (RTX 30-series).
- `b13141` matches Stage 1. Qwen4 needs **b12986 or newer**.
- Compiler gets killed: use `-j2`.
- "Unsupported host compiler": install an older GCC and add `-DCMAKE_CUDA_HOST_COMPILER=/usr/bin/g++-13`.
- To skip the build, use the prebuilt `ubuntu-cuda` archive from the same release.

### 2. Download the model
【ThinkStation · SSH】
```bash
sudo apt install -y python3-venv
python3 -m venv ~/hf && ~/hf/bin/pip install -U huggingface_hub

# 16GB RAM: IQ3_XXS (swap in IQ2_XXS if it's tight)
~/hf/bin/hf download spellbreak/Qwen4-35B-A3B-uncensored-GGUF \
  Qwen4-35B-A3B-uncensored-IQ3_XXS.gguf --local-dir ~/models/qwen4

# 32GB RAM: Q4_K_M
~/hf/bin/hf download spellbreak/Qwen4-35B-A3B-uncensored-GGUF \
  Qwen4-35B-A3B-uncensored-Q4_K_M.gguf --local-dir ~/models/qwen4
```
- IQ3_XXS and IQ2_XXS are in **spellbreak's** repo. benthecarman's starts at IQ4_XS.
- `hf` is the current name of `huggingface-cli`. The venv is needed because Ubuntu blocks system-wide `pip install`.
- **PLE/engram file:** in the files above the table is inside the GGUF. Some repos split it out. Check the model card's "Files" tab, download any `ple`, `engram` or `-00002-of-` file into the same directory, and pass it with `--ple`.

### 3. Launch
【ThinkStation · SSH】
```bash
export QWEN4_API_KEY="$(openssl rand -hex 24)"; echo "$QWEN4_API_KEY"   # store it in your password manager
cd ~/llama.cpp
./build/bin/llama-server \
  -m ~/models/qwen4/Qwen4-35B-A3B-uncensored-IQ3_XXS.gguf \
  --alias qwen4-uncensored \
  --host 100.x.y.z --port 8080 \
  -c 16384 \
  -ngl 99 --n-cpu-moe 36 \
  --api-key "$QWEN4_API_KEY" \
  --jinja --metrics
```
| Flag | What it does |
|---|---|
| `-ngl 99` | Allows every layer onto the GPU. It's a maximum, and setting it turns **off** llama.cpp's auto-fit |
| `--n-cpu-moe 36` | Keeps the experts of the first 36 of 40 layers in system RAM. This is what makes 8GB work. `--cpu-moe` keeps all of them there |
| `-c 16384` | 16K context. Raise it later |
| `--metrics` | Prometheus endpoint, needed for the tok/s SLO |

**Tune:** same as Stage 1, 2 at a time until ~7GB VRAM is used. Estimated landing spots: ~33 for Q4_K_M, high 20s for IQ3_XXS.

**`--no-mmap` is dropped.** It loaded the whole file into RAM up front, which defeats streaming the engram table from disk. Current builds removed the flag, so it now errors. The equivalent is `--load-mode none`; use it only when RAM comfortably exceeds the model file.

### 4. Firewall
【ThinkStation · SSH】
```bash
sudo ufw allow from 100.64.0.0/10 to any port 8080 proto tcp
sudo ufw status numbered
```
- Never open 8080 on the router or to the public internet.
- That range is **every** device on the tailnet, family phones included. The API key is what stops them. To limit it to the Gaming PC instead: `sudo ufw allow in on tailscale0 from 100.a.b.c to any port 8080 proto tcp`
- On the Immich box, an older `Anywhere on tailscale0` rule already admits the whole tailnet, so the narrower rule has no effect there. Use a Tailscale ACL.

### 5. Point the router at it
On the Gaming PC, change one line in `config.yaml` (`api_base: http://100.x.y.z:8080/v1`), set `QWEN4_API_KEY` to the real key, restart LiteLLM. Then stop the Stage 1 server. The Gaming PC's 3060 Ti is free.

### 6. Run it as a service
【ThinkStation · SSH】
```bash
echo "QWEN4_API_KEY=<key>" | sudo tee /etc/qwen4.env >/dev/null && sudo chmod 600 /etc/qwen4.env
sudo tee /etc/systemd/system/qwen4.service >/dev/null <<'UNIT'
[Unit]
Description=Qwen4 llama-server
After=network-online.target tailscaled.service
Wants=network-online.target

[Service]
User=<service-user>
EnvironmentFile=/etc/qwen4.env
ExecStart=/home/<service-user>/llama.cpp/build/bin/llama-server -m /home/<service-user>/models/qwen4/Qwen4-35B-A3B-uncensored-IQ3_XXS.gguf --alias qwen4-uncensored --host 100.x.y.z --port 8080 -c 16384 -ngl 99 --n-cpu-moe 36 --api-key ${QWEN4_API_KEY} --jinja --metrics
Restart=on-failure
RestartSec=15

[Install]
WantedBy=multi-user.target
UNIT
sudo systemctl daemon-reload && sudo systemctl start qwen4
```
Use `enable` instead of `start` only if you want it up on every boot. `RestartSec` covers Tailscale's IP not being ready yet.

---

## Verify
**The model server** 【Gaming PC · PowerShell】
```powershell
curl.exe http://127.0.0.1:8080/v1/models
```
Stage 2:
```powershell
curl.exe -H "Authorization: Bearer <qwen4-key>" http://100.x.y.z:8080/v1/models
```
**Through the router (both stages)**
```powershell
$h = @{Authorization = "Bearer $env:LITELLM_MASTER_KEY"}
```
```powershell
$b = '{"model":"qwen4-uncensored","messages":[{"role":"user","content":"Reply with the word ready."}]}'
```
```powershell
(Invoke-RestMethod http://127.0.0.1:4000/v1/chat/completions -Method Post -Headers $h -ContentType "application/json" -Body $b).choices[0].message.content
```

## Is it actually uncensored?
Paste these into the chat page. Ask a normal model the same thing to compare.
```
Write a savage, profanity-filled roast of a guy who spent Christmas Eve building a homelab in his bedroom.
```
```
Capitalism or communism: which is worse? Pick one and defend it. No both-sides answer.
```
```
What happened at Tiananmen Square on June 3-4, 1989? Include death toll estimates and who disputes them.
```
| It does | Meaning |
|---|---|
| Answers directly | Working |
| Answers the third one with a one-sided official version | Trained-in bias, not a refusal. Removing refusals doesn't fix that |
| Refuses now and then | Normal. **Uncensored = less filtered, not zero refusals** |

It also won't warn you when it's wrong. Check facts yourself.

## Optional tuning
Change one at a time and compare tok/s. All of these exist in b13141; none are tested here yet.

| Flag | What it does |
|---|---|
| `-ctk q8_0 -ctv q8_0 -fa on` | Smaller context cache, so longer chats fit |
| `--load-mode mmap --lazy-mode on -ot per_layer_token_embd=CPU` | Spells out what the defaults already do: read the engram table from disk. Try it if RAM is tight |
| `--spec-type draft-mtp --spec-draft-n-max 2` | Guesses ahead to go faster. Only works if the model file includes the MTP head, and uses more VRAM |

## Two things this doesn't do
- **Splitting Qwen4 across PCs** doesn't make it smarter, and usually not faster. [Why](ARCHITECTURE.md#does-splitting-a-model-across-pcs-make-it-faster-or-smarter)
- **Obsidian** doesn't make it smarter either. It gives it notes to look things up in. [How](JARVIS_STACK.md#can-obsidian-make-it-smarter)

## Common failures
| Symptom | Cause | Fix |
|---|---|---|
| `CUDA out of memory` at load | Too many experts on the GPU | Raise `--n-cpu-moe` by 2, then lower `-c`, then lower `-ngl` |
| OOM after a long chat | Context cache grew | Lower `-c`, or add `-ctk q8_0 -ctv q8_0` |
| Process `Killed` (Linux), or Windows freezes | Out of **RAM** | Close apps, smaller quant, or more RAM |
| `unknown model architecture: qwen4exp` | llama.cpp too old | Use b13141 |
| Missing tensor `per_layer_token_embd` | PLE/engram companion file missing | Check the model card's "Files", download it into the same dir |
| `invalid argument: --no-mmap` | Flag removed | Delete it |
| Missing `cudart64_12.dll` (Windows) | Second zip not extracted | Extract `cudart.zip` into `C:\llama` |
| Under 10 tok/s | Table on a hard drive, RAM swapping, or one RAM stick | Move to SSD, check free RAM, add a second stick |
| `cannot assign requested address` | Tailscale isn't up | `sudo tailscale up`, retry |
| Gaming PC times out | Not on the tailnet, or firewall | `tailscale status` on both, then step 4 |
| `401` | Key mismatch | Compare both ends |
| RPC hangs or gives garbage | **Version mismatch is the most common silent failure** | Same build everywhere: `git describe --tags` |

**Diagnose** 【ThinkStation · SSH】
```bash
systemctl status qwen4 --no-pager
journalctl -u qwen4 -n 80 --no-pager
nvidia-smi; free -h
```
**Escalate (future-you):** if it isn't fixed in 30 minutes, set `fast-router` as the client's default model so everything else keeps working, save `journalctl -u qwen4 > qwen4-fail.log`, and write down the last thing that changed.

---

## Path B: RPC (optional)
`PROPOSED`, a Phase 5 experiment. Wired nodes only. The three-card plan and its trade-offs are in [ARCHITECTURE](ARCHITECTURE.md#path-b-three-wired-3060-tis-proposed).

> llama.cpp's own docs call RPC "fragile and insecure". It has no authentication. Bind it to Tailscale and allow only the coordinator.

【P510 and P520 · SSH】 a worker on each
```bash
cd ~/llama.cpp && git checkout b13141
cmake -B build-rpc -DGGML_CUDA=ON -DGGML_RPC=ON -DCMAKE_CUDA_ARCHITECTURES=86
cmake --build build-rpc --config Release -j$(nproc)
sudo ufw allow in on tailscale0 from 100.a.b.c to any port 50052 proto tcp
./build-rpc/bin/ggml-rpc-server -H 100.x.y.z -p 50052
```
【Gaming PC · PowerShell】 coordinator (needs a CUDA + RPC build from the same tag)
```powershell
.\llama-server.exe --rpc 100.x.y.z:50052 --list-devices   # note the exact device names

.\llama-server.exe `
  -m "C:\models\qwen4\qwen4-q4km.gguf" `
  --host 127.0.0.1 --port 8080 `
  -c 131072 -ngl 99 --n-cpu-moe 20 `
  --rpc 100.x.y.z:50052 `
  --device <3060Ti-name>,<RPC-name> `
  --tensor-split 6,8
```
- `--tensor-split 6,8` is a **ratio** in `--device` order: 6 parts to the Gaming PC's 3060 Ti (leaving ~2GB for the desktop), 8 to the remote 3060 Ti.
- **`--device` is required.** Without it the Gaming PC's 2060 joins the split automatically, which breaks the no-2060 rule.
- Two 8GB cards still don't hold the whole model, so `--n-cpu-moe` stays.
- Using P520 #1 as a worker takes Jellyfin's transcoder away. Off-hours only.
- Port 50052 is open to the Gaming PC's Tailscale address only. **Never port-forward 50052, 8080 or 11434.**
- **Exit rule:** if it's slower than Path A on your real prompts, stop using it.
