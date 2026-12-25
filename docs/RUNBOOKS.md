# Service Runbooks

> **Truth status:** `VERIFIED` confirmed by the owner or by output from the machine · `MEASURED` a real number from this lab · `UNVERIFIED` not checked yet · `PROPOSED` an idea, not agreed · `REJECTED` ruled out or deferred, with the reason · ❓ unknown

Qwen4 has its own: [RUNBOOK_qwen4_node.md](RUNBOOK_qwen4_node.md). Placeholders only; fill in real values from your password manager, never here.

## Immich
> **The Immich box is NOT the Qwen4 node** (8GB until upgraded; its 3060 Ti is not currently assigned to AI). If you upgrade the Immich box's RAM, decide explicitly whether the 3060 Ti moves to AI duty or stays with photos — do not silently repurpose it.

**Symptoms:** app says "server not reachable", uploads stall, web page won't load.

**Diagnose** 【P510 Immich · SSH】
```bash
cd ~/immich-app && docker compose ps
docker compose logs --tail 60 immich-server
df -h /srv/photos /srv/photos-backup /        # full disk?
findmnt /srv/photos /srv/photos-backup        # both must print
```
**Fix**
| Finding | Do |
|---|---|
| Containers down | `docker compose up -d` |
| `/srv/photos` not mounted | **Stop Immich first** (`docker compose down`), then `sudo mount -a`, then start. Otherwise it writes to the OS disk |
| Database errors after a power cut | Don't delete anything. Restore the newest dump from `/srv/photos/backups/` |
| Works at home, not away | Tailscale problem, see below |

**Backup schedule** ✅ installed Dec 25 `VERIFIED`. Cron silently skipped any night the box was off. This timer catches up at the next boot (catch-up itself `UNVERIFIED`).
```bash
sudo tee /etc/systemd/system/photos-backup.service >/dev/null <<'UNIT'
[Unit]
Description=Copy photo library to the backup disk
RequiresMountsFor=/srv/photos /srv/photos-backup
AssertPathIsMountPoint=/srv/photos
AssertPathIsMountPoint=/srv/photos-backup
[Service]
Type=oneshot
ExecStart=/usr/bin/rsync -a /srv/photos/ /srv/photos-backup/
UNIT
sudo tee /etc/systemd/system/photos-backup.timer >/dev/null <<'UNIT'
[Unit]
Description=Nightly photo backup, catches up if the box was off
[Timer]
OnCalendar=*-*-* 03:00:00
# this is the box's own clock. If it's set to UTC, pick the hour that is evening for you
Persistent=true
[Install]
WantedBy=timers.target
UNIT
sudo systemctl daemon-reload && sudo systemctl enable --now photos-backup.timer
sudo systemctl start photos-backup.service && systemctl status photos-backup.service --no-pager
```
The old cron line is commented out.

**Is the database in the backup?** Yes `VERIFIED`: Immich writes dumps to `/srv/photos/backups`, and the job copies all of `/srv/photos`. One gap: Immich makes the dump at 2 AM by its own clock and **skips it if the box is off**. Move it to an evening hour under Administration → Settings → Database Dump Settings, at least an hour before the copy runs.

**This is still a copy, not a backup.** Both disks are in the same PC. Off-site is roadmap item #3.

### Restore test
Proves that the **second disk alone** can bring back your database and every photo. It uses a throwaway database and never touches the real one. Allow 30 minutes. Tested on dummy data with a damaged and a missing file; both were caught.

【P510 #1 · SSH】 one line at a time, same window throughout.

**1.** Starts a stopwatch *(Undo: nothing to undo)*
```bash
SECONDS=0
```
**2.** Finds the newest database dump on the **backup** disk *(Undo: nothing to undo)*
```bash
DUMP=$(sudo ls -t /srv/photos-backup/backups/ | grep sql.gz | head -1); echo "$DUMP"
```
**3.** Checks the dump isn't corrupt. **Expect** `dump OK` *(Undo: nothing to undo)*
```bash
sudo gunzip -t "/srv/photos-backup/backups/$DUMP" && echo "dump OK"
```
**4.** Starts an empty throwaway database, using the same version as the real one *(Undo: step 11)*
```bash
docker run -d --name restore-test --shm-size 128m -e POSTGRES_PASSWORD=test -e POSTGRES_DB=immich "$(docker inspect -f '{{.Config.Image}}' immich_postgres)"
```
**5.** Gives it time to start *(Undo: nothing to undo)*
```bash
sleep 30; docker exec restore-test pg_isready -U postgres
```
**6.** Loads the dump into the throwaway. **Expect** `DATABASE RESTORED` *(Undo: step 11)*
```bash
sudo gunzip --stdout "/srv/photos-backup/backups/$DUMP" | sed "s/SELECT pg_catalog.set_config('search_path', '', false);/SELECT pg_catalog.set_config('search_path', 'public, pg_catalog', true);/g" | docker exec -i restore-test psql -U postgres -d immich --single-transaction --set ON_ERROR_STOP=on > /dev/null && echo "DATABASE RESTORED"
```
**7.** Counts photos in the restored copy *(Undo: nothing to undo)*
```bash
docker exec restore-test psql -U postgres -d immich -tAc 'select count(*) from asset'
```
**8.** Counts photos in the live one. **Expect** the same, or a few more if phones uploaded since *(Undo: nothing to undo)*
```bash
docker exec immich_postgres psql -U postgres -d immich -tAc 'select count(*) from asset'
```
**9.** Lists every original with the fingerprint Immich took at upload *(Undo: step 11)*
```bash
docker exec restore-test psql -U postgres -d immich -tAc 'select encode(checksum,$$hex$$) || $$  /srv/photos-backup/$$ || substr("originalPath",7) from asset where not "isExternal" and "deletedAt" is null and "originalPath" like $$/data/%$$' > /tmp/photos.sha1; wc -l /tmp/photos.sha1
```
**10.** Re-reads every photo on the backup disk and compares. Takes minutes. **Expect** `ALL PHOTOS OK` *(Undo: nothing to undo)*
```bash
sudo sha1sum -c --quiet /tmp/photos.sha1 && echo "ALL PHOTOS OK"; echo "took $((SECONDS/60)) minutes"
```
**11.** **Cleanup:** deletes the throwaway database and the list *(Undo: this is the undo)*
```bash
docker rm -fv restore-test; rm /tmp/photos.sha1
```

**If step 9 prints 0:** photo paths don't start with `/data/`. Stop, clean up with step 11, and look at `select "originalPath" from asset limit 3`.
**If step 10 prints `FAILED`:** that photo is damaged or missing on the backup disk. Copy the names down before anything else runs.

**Write it down.** This table is the resume evidence:
| Date | Dump used | Photos in dump / live | Checksums | Minutes (RTO) | Gaps found |
|---|---|---|---|---|---|
| | | | | | |

**Docker/UFW gap:** Immich's port is published by Docker, which bypasses UFW. The rule that actually controls it is in [FAANG_UPGRADES.md](FAANG_UPGRADES.md#docker-published-ports-skip-ufw).

**Escalate (future-you):** photos are plain files under `/srv/photos`. Worst case, copy them off by hand and rebuild Immich around them.

## Jellyfin
**Symptoms:** buffering, "playback failed", kiosk stuck on a black screen.

**Diagnose** 【P520 · SSH】
```bash
docker ps --format '{{.Names}}\t{{.Status}}'
docker logs --tail 60 jellyfin
docker exec jellyfin nvidia-smi               # can the container see the GPU?
nvidia-smi                                    # is something else eating VRAM?
df -h /srv/media
```
**Fix**
| Finding | Do |
|---|---|
| "failed to discover GPU vendor from CDI" | `sudo nvidia-ctk cdi generate --output=/etc/cdi/nvidia.yaml`, restart the container (Day 1 fix) |
| VRAM full | Stop the batch model or RPC worker. Jellyfin has priority on this card |
| Driver/library mismatch after an update | Reboot the P520 |
| Kiosk only | Reboot the micro. If it dies 8 seconds into boot, check `thermal.crt=-1` is still in GRUB (Day 4) |

**Escalate:** turn off hardware transcoding in the dashboard. Slower, but it plays.

## LiteLLM router
**Symptoms:** every AI client fails at once.

**Diagnose** 【Gaming PC · PowerShell】
```powershell
curl.exe -H "Authorization: Bearer $env:LITELLM_MASTER_KEY" http://127.0.0.1:4000/v1/models   # router up?
curl.exe http://127.0.0.1:11434/api/tags          # Ollama up?
curl.exe http://127.0.0.1:8080/v1/models          # Qwen4 up? (Stage 1)
curl.exe -H "Authorization: Bearer <qwen4-key>" http://100.x.y.z:8080/v1/models   # Qwen4 up? (Stage 2)
```
**Fix**
| Finding | Do |
|---|---|
| First fails | Restart LiteLLM (command in [ARCHITECTURE.md](ARCHITECTURE.md#litellm-setup)) and read the startup error |
| Second fails | Start Ollama |
| Qwen4 fails | [Qwen4 runbook](RUNBOOK_qwen4_node.md#common-failures) |
| "Unable to connect" on port 4000 | The router isn't running. Double-click `C:\llama\start-router.bat`, wait for `Uvicorn running` |
| "refused to start: no master key" | `LITELLM_MASTER_KEY` isn't set in this window. Open a new one, or redo the [Keys step](ARCHITECTURE.md#litellm-setup) |
| Every client gets `401` | The client isn't sending the master key |
| Broke after `pip install -U` | `pip install -r C:\litellm-venv\requirements.lock` |
| `UnicodeEncodeError` at startup | Set `PYTHONUTF8=1` |

**Escalate:** point the client straight at Ollama (`http://127.0.0.1:11434/v1`).

**Rebuild from scratch.** `C:\litellm-venv\config.yaml`:
```yaml
model_list:
  - model_name: qwen4-uncensored
    litellm_params:
      model: openai/qwen4-uncensored
      api_base: http://127.0.0.1:8080/v1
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
Keys, saved to the Windows account (open a new window afterwards):
```powershell
[Environment]::SetEnvironmentVariable("LITELLM_MASTER_KEY", "sk-" + [guid]::NewGuid().ToString("N") + [guid]::NewGuid().ToString("N"), "User")
```
```powershell
[Environment]::SetEnvironmentVariable("QWEN4_API_KEY", "local", "User")
```
Start:
```powershell
C:\litellm-venv\Scripts\litellm.exe --config C:\litellm-venv\config.yaml --host 127.0.0.1 --port 4000
```

## Tailscale
**Symptoms:** services work at home and not away, or `100.x` addresses time out.

**Diagnose** 【the unreachable box · SSH over LAN, or its keyboard】
```bash
tailscale status
tailscale netcheck
sudo systemctl status tailscaled --no-pager
```
**Fix**
| Finding | Do |
|---|---|
| Client device isn't in the list | Install and sign in. `100.x` only works from devices on the tailnet |
| "Logged out" or key expired | `sudo tailscale up`, approve in the browser. For servers, disable key expiry in the admin console |
| Listed, but one port fails | Firewall on the target: `sudo ufw status verbose` |
| Slow | `tailscale ping 100.x.y.z`. "via DERP" means it's relayed; usually clears by itself |

**Escalate:** at home, use the LAN IP. Away, there's no other way in, **by design**. Keep 2FA and recovery codes for the sign-in account somewhere that isn't this lab.

## Dashboard screen (OptiPlex #2)
Opens the dashboard on the box's own display at power-on. Service: `dashboard-screen`. A blinking cursor for about a minute after boot is normal; it's waiting for the dashboard container.

**Diagnose** 【OptiPlex #2 · SSH】
```bash
pct list                                      # is "apps" running?
systemctl status dashboard-screen --no-pager
journalctl -b _UID=$(id -u kiosk) -n 40 --no-pager
```
**Fix**
| Finding | Do |
|---|---|
| `apps` stopped | `pct start <number>` |
| Service restarting over and over | Read the last command's output |
| Want the login screen back | `systemctl disable --now dashboard-screen && systemctl enable --now getty@tty1` |

## Notes search (Obsidian + RAG) `PROPOSED`
Not built. Design and tool choice: [JARVIS_STACK](JARVIS_STACK.md#can-obsidian-make-it-smarter). If it gets built, these are the failures to expect:

| Symptom | Likely cause | Fix |
|---|---|---|
| Says a note doesn't exist | Not indexed since you wrote it | Re-run the indexer |
| Right topic, wrong answer | Chunks too big, or too few returned | Try 500-token chunks, return 5-8 |
| Every search fails after a model change | Embeddings from two models mixed | Delete the index, rebuild with one model |
| Worse answers than without it | It's stuffing in irrelevant notes | Set a minimum match score |

The index is disposable. Back up the notes, not the index.
