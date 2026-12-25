# From Homelab to Production Patterns

> **Truth status:** `VERIFIED` confirmed by the owner or by output from the machine · `MEASURED` a real number from this lab · `UNVERIFIED` not checked yet · `PROPOSED` an idea, not agreed · `REJECTED` ruled out or deferred, with the reason · ❓ unknown

> No IPs, hostnames, usernames, passwords or keys. Placeholders only.

**The principle: one deeply-finished pattern beats five half-built ones.** An interviewer will ask "what broke, and how did you know?" A repo with tested restores and one real incident write-up answers that. Twelve half-configured tools don't.

## Order
**Virtualize → IaC → GitOps → k3s → CI/CD → LGTM → Security-as-code → AI serving**

IaC before k3s makes k3s dramatically less painful: you'll rebuild the cluster several times, and that should be one command.

| Step | Gate | Finished means |
|---|---|---|
| Virtualize | Proxmox answered (ADR-005) | A VM is restored from backup, not just created |
| IaC | Virtualize | `terraform destroy && apply` returns the same VM |
| GitOps | IaC | A manual change is reverted automatically |
| k3s | 32GB+ host | Drain a node, services stay up |
| CI/CD | GitOps | A bad config fails the PR |
| LGTM | k3s | One request traced from click to log line |
| Security as code | IaC | Audit goes red when you break a host on purpose |
| AI serving | GPU node + RAM | Two models share one GPU without OOM |

**The RAM upgrade is a hardware change, not a config change** — document it in [FLEET.md](FLEET.md) and the build log, not in Terraform.

### Why the RAM upgrade matters for Phase 4
| Box | RAM | GPU |
|---|---|---|
| R630 | 64GB `UNVERIFIED` | None |
| ThinkStations | 8GB each | 3060 Ti in P510 #1 and P520 #1 |

Upgrading one ThinkStation closes that gap for **a single AI node**. It does **not** give GPU passthrough into k3s, which still needs a capable Proxmox host (G1, [ADR-005](ADR-005-proxmox-status.md)). 16GB is enough for Qwen4 or for a small cluster, not both.

**Doable now, no new hardware:** SLOs, runbooks, ADRs, restore test, alert tests, Ansible on existing boxes. Start here.

---

## Every resume claim needs evidence
"I have a homelab" is not a resume line. "I restored my photo platform from backup in *N* minutes and documented the recovery time" is.

| Claim | Evidence to keep in the repo | Have it? |
|---|---|---|
| Tested backups | Filled-in [restore log](RUNBOOKS.md#restore-test) with minutes | Not yet |
| Self-hosted LLM on 8GB of VRAM | 21.4 tok/s, the flags, and why each one | ✅ `MEASURED` |
| Infrastructure as code | Playbook + a run that reports `changed=0` | Not yet |
| Monitoring | Dashboard screenshot (no hostnames), one alert that really fired | Partly |
| Incident response | One write-up: the "port audit clean" mistake is a good one | Material exists |
| Security | Before/after of the Docker firewall gap | Not yet |

Never put a number on the resume that isn't in the repo.

---

## Best value
**Free, on hardware you own**
| Do | Status | Benefit | Catch |
|---|---|---|---|
| P510 #1's idle 3060 Ti → Immich face and search jobs, or batch embeddings | `PROPOSED` | Uses an idle GPU for what the box already does | Check it's idle; do it after the restore test |
| Pi 3 → Pi-hole | Agreed, Phase 2 | House-wide ad blocking | See below |
| R330 → second local backup | `PROPOSED` | Copy in a different PC | Unknown drives, needs power |
| Beelink → always-on dashboard | `PROPOSED` | Dashboard while everything else is off | Only if you miss it |
| Ansible → one playbook, one host, then reuse | Agreed, Phase 2 | The differentiator | Test on a box you can reach by keyboard |
| Spare micros → Tailscale exit node, second Pi-hole, portfolio site | `PROPOSED` | Low power, fine to leave on | Atom + 4GB: no Kubernetes, no AI |

**Off-site photos:** Backblaze B2 would be about $0.15/month for the whole 29GB library, but it's `REJECTED` for now (no income yet). Until then, a free copy on a second PC: [FLEET P13](FLEET.md#proposed-fleet-additions). A new 4TB drive costs $160-250 now, not $70-80.

**Bigger, later:** verify the R630's RAM → real Proxmox lab. Qwen4 on P510 #1 only with registered RAM, **IQ3_XXS at 16GB** (Q4_K_M does not fit).

**Polish:** one runbook per service ✅, SMART and disk-full alerts, a sanitized architecture write-up in the README.

### Pi-hole catch
1. **Many internet-provider routers won't let you change the DNS server they hand out.** If yours won't, either turn off the router's DHCP and let Pi-hole do it, or set DNS on each device by hand.
2. **IPv6 can go around it**, because the router may still announce its own DNS there.
3. **The Pi has to stay on 24/7.** If it runs DHCP or DNS for the house and goes off, everyone's internet looks broken. It's the one exception to "machines are off."

**Start safe:** point only your own PC at it for a week. Move the house over after.

---

## Skip list
Deliberately deferred, and why. All `REJECTED` for now.

| Skip | Why | Come back when |
|---|---|---|
| VLANs | No managed switch confirmed | Cameras (then they're mandatory) |
| Kubernetes | Not on 8GB machines | Phase 4 host exists |
| Reverse proxy + SSO | Tailscale only, nothing public | Before anything goes public |
| Backblaze B2 | No income yet | There's income. ~$0.15/month |
| Bots and agents | Owner's decision. A working router is not a reason to start | Phase 5 |
| P520 #2's power supply | $80-120 *est.*, most of the budget, and nothing is waiting on it | Money allows, or ADR-006 option D |
| Another GPU | Already four | A 24GB card gets cheap |
| R630 as Proxmox host today | Loud, power-hungry, RAM unverified | Learning Proxmox at scale |
| Always-on AI | The machines are off when unused | That changes

---

## SLOs and error budgets
| Service | SLO | SLI (how it's measured) | Error budget |
|---|---|---|---|
| Immich | 99.5% available | Uptime Kuma probe, 60s | 0.5% = 3.6 h per 30 days of 24/7 service |
| Jellyfin | Transcode startup p95 < 2s | Scripted test stream, daily | 5% of starts may be slower |
| Qwen4 | Decode ≥ 15 tok/s (now 21.4 `MEASURED`) | llama-server `/metrics` | 5% of requests may be slower |
| Backup restore | 100% success, monthly test | Exit code of the restore job | **Zero.** One failure stops other work |

> **The lab isn't on 24/7 yet**, so a calendar-based 99.5% would fail on day one. Until it is, measure only inside a declared **service window** (e.g. 5 PM-midnight = 210 h per 30 days, budget ≈ 1 h) and pause the monitor outside it. State it plainly: **scoped to the service window because the machines are off.** A scoped SLO you meet beats a 24/7 one you don't.

**Policy:** budget spent → no new features on that service until the cause is fixed and written up.

## Observability
```
NOW     exporters ─► Prometheus ─► Grafana        Uptime Kuma ─► alerts

TARGET  apps ─ OTLP ─► OpenTelemetry ─┬─ logs ────► Loki  ─┐
(Phase 4)              Collector      ├─ traces ──► Tempo ─┼─► Grafana
                                      └─ metrics ─► Mimir ─┘
                       Prometheus rules ─► Alertmanager ─► phone
```
Stays in Phase 4: Loki, Tempo and Mimir won't fit beside everything else on an 8GB node. **Alert rules and their tests can start now**, since Prometheus already runs.

`alerts.yml`
```yaml
groups:
  - name: homelab
    rules:
      - alert: Qwen4Slow
        expr: llamacpp:predicted_tokens_seconds < 15 and llamacpp:predicted_tokens_seconds > 0
        for: 10m
        labels: {severity: warning}
        annotations:
          summary: "Qwen4 decode below the 15 tok/s SLO"
          runbook: "docs/RUNBOOK_qwen4_node.md"

      - alert: RestoreTestFailed
        expr: homelab_restore_test_success == 0
        labels: {severity: critical}
        annotations:
          summary: "The last restore test failed"

      - alert: RestoreTestStale
        expr: time() - homelab_restore_test_timestamp_seconds > 35 * 86400
        labels: {severity: critical}
        annotations:
          summary: "No restore test in 35 days"
```
`alerts_test.yml`
```yaml
rule_files: [alerts.yml]
evaluation_interval: 1m
tests:
  - interval: 1m
    input_series:
      - series: 'llamacpp:predicted_tokens_seconds'
        values: '8x20'
      - series: 'homelab_restore_test_success'
        values: '1x5 0x20'
    alert_rule_test:
      - eval_time: 5m
        alertname: Qwen4Slow
        exp_alerts: []
      - eval_time: 15m
        alertname: Qwen4Slow
        exp_alerts:
          - exp_labels: {severity: warning}
            exp_annotations:
              summary: "Qwen4 decode below the 15 tok/s SLO"
              runbook: "docs/RUNBOOK_qwen4_node.md"
      - eval_time: 4m
        alertname: RestoreTestFailed
        exp_alerts: []
      - eval_time: 10m
        alertname: RestoreTestFailed
        exp_alerts:
          - exp_labels: {severity: critical}
            exp_annotations:
              summary: "The last restore test failed"
```
```bash
promtool test rules alerts_test.yml
```

---

## Backups: 3-2-1 with a restore test
| Copy | Where | Protects against |
|---|---|---|
| 1. Live | 4TB disk | nothing |
| 2. Local | `rsync` to the 2TB disk (now) → ZFS snapshots (once a ZFS box exists) | Dead disk, deleted photo |
| 3. Second PC `PROPOSED` | Restic → a PC already owned, over SSH. $0 | The Immich PC dying. Fire and theft only if that PC is in another house |
| Later: cloud `REJECTED` for now (no income) | Restic → Backblaze B2, encrypted. $6.95/TB/month, first 10GB free, downloads free up to 3x what you store | Fire, theft, power surge, ransomware |

- Copies 1 and 2 share one PC and one power supply today, so **this isn't 3-2-1 yet**. It's a copy, not a backup.
- **Photos are on ext4, not ZFS** (OWC portability rule), and ext4 has no snapshots. **Restic covers it until ZFS exists on a new box** (R330 or the Proxmox host). Never reformat the current drives for it.
- The 2TB backup disk is half the size of the library disk. Alert at 1.6TB used.
- Keep the Restic password in your password manager **and** on paper. Without it the B2 copy is unrecoverable.

> **Restic is not installed yet.** The scripts below are tested on dummy data and are the target for roadmap #3. Today, use the [manual restore test](RUNBOOKS.md#restore-test).

*A backup you haven't restored is a hope, not a backup.*

**What the test restores:** the latest Immich snapshot goes to a scratch directory, then file count and SHA-256 checksums are compared with a manifest made at backup time. A test that doesn't name what it restores becomes a cron job that silently does nothing.

`immich-backup.sh` 【P510 Immich · root】
```bash
#!/usr/bin/env bash
# Needs RESTIC_REPOSITORY, RESTIC_PASSWORD_FILE and (for B2) B2_ACCOUNT_ID, B2_ACCOUNT_KEY
set -euo pipefail
SRC="${SRC:-/srv/photos}"
MANIFEST="${MANIFEST:-/var/lib/homelab/immich.sha256}"

mkdir -p "$(dirname "$MANIFEST")"
cd "$SRC"
dirs=()
for d in library upload; do [ -d "$d" ] && dirs+=("$d"); done
[ "${#dirs[@]}" -gt 0 ] || { echo "no originals under $SRC, is the disk mounted?" >&2; exit 1; }
find "${dirs[@]}" -type f -print0 | sort -z | xargs -0 -r sha256sum > "$MANIFEST"
[ -s "$MANIFEST" ] || { echo "manifest is empty, refusing to back up" >&2; exit 1; }

restic backup --tag immich "$SRC" "$MANIFEST"
restic forget --tag immich --keep-daily 7 --keep-weekly 4 --keep-monthly 12 --prune
```
`immich-restore-test.sh` 【P510 Immich · root, monthly】
```bash
#!/usr/bin/env bash
set -uo pipefail
SRC="${SRC:-/srv/photos}"
MANIFEST="${MANIFEST:-/var/lib/homelab/immich.sha256}"
SCRATCH_BASE="${SCRATCH_BASE:-/var/tmp}"
PROM="${PROM:-/var/lib/node_exporter/textfile/restore_test.prom}"

scratch="$(mktemp -d "$SCRATCH_BASE/restore-test.XXXXXX")"
trap 'rm -rf "$scratch"' EXIT

run_test() {
  restic check || return 1
  restic restore latest --tag immich --target "$scratch" || return 1
  local want got
  want=$(wc -l < "$scratch$MANIFEST") || return 1
  got=$(cd "$scratch$SRC" && find library upload -type f 2>/dev/null | wc -l) || return 1
  echo "files in manifest: $want, restored: $got"
  [ "$want" -gt 0 ] && [ "$got" -ge "$want" ] || return 1
  (cd "$scratch$SRC" && sha256sum --quiet -c "$scratch$MANIFEST") || return 1
}

if run_test; then ok=1; else ok=0; fi
mkdir -p "$(dirname "$PROM")"
printf 'homelab_restore_test_success %d\nhomelab_restore_test_timestamp_seconds %d\n' \
  "$ok" "$(date +%s)" > "$PROM.tmp" && mv "$PROM.tmp" "$PROM"
[ "$ok" = 1 ] && echo "RESTORE TEST PASSED" || { echo "RESTORE TEST FAILED" >&2; exit 1; }
```
- Scratch needs as much free space as the library. It downloads the whole snapshot, so check B2's egress terms as the library grows.
- This proves the **files**. Twice a year, also load the newest dump from `backups/` into a throwaway Immich to prove the **database**.

---

## Security as code
Ansible, idempotent, same roles on every host:

| Control | Where |
|---|---|
| SSH key-only, no root login | All Linux hosts |
| Unattended security upgrades | All Linux hosts |
| UFW default-deny | All Linux hosts. This supersedes "skip UFW on LAN-only machines" |
| fail2ban | Where password login still exists. Little value on key-only SSH |
| Docker port guard (below) | Every Docker host |
| Daily compliance audit | All, reports to Prometheus |

`harden.yml`
```yaml
- name: Baseline hardening
  hosts: linux
  become: true
  tasks:
    - name: SSH key-only, no root
      ansible.builtin.copy:
        dest: /etc/ssh/sshd_config.d/00-hardening.conf
        mode: "0644"
        content: |
          PermitRootLogin no
          PasswordAuthentication no
          KbdInteractiveAuthentication no
          PubkeyAuthentication yes
      notify: Reload ssh

    - name: Automatic security updates
      ansible.builtin.apt:
        name: unattended-upgrades
        state: present
        update_cache: true

    - name: Compliance check, fails if the effective config drifted
      ansible.builtin.command: sshd -T
      register: sshd_effective
      changed_when: false
      failed_when: >-
        'passwordauthentication no' not in sshd_effective.stdout or
        'permitrootlogin no' not in sshd_effective.stdout

  handlers:
    - name: Reload ssh
      ansible.builtin.service:
        name: ssh
        state: reloaded
```
**Lockout risk:** only run this on a host where key login is already proven, with a second session open.

### Docker-published ports skip UFW
The gap most homelabbers miss, and it applied here: Day 6 called the Immich box "gated by the firewall", but Docker [diverts published-port traffic before it reaches UFW's rules](https://docs.docker.com/engine/network/packet-filtering-firewalls/). Immich answers the LAN whatever UFW says. It isn't on the public internet (no port-forward), so this is a wrong belief to fix, not a breach.

`/etc/nftables.d/docker-guard.nft` (replace `LAN_IF` and the subnet)
```
table inet docker_guard
delete table inet docker_guard
table inet docker_guard {
  chain forward {
    type filter hook forward priority filter - 10; policy accept;
    ct state established,related accept
    iifname "LAN_IF" ct status dnat ct original proto-dst 2283 ip saddr 192.168.x.0/24 accept
    iifname "LAN_IF" ct status dnat counter drop
  }
}
```
Only the ports listed answer on the LAN, now and for every container you add later. Tailscale traffic arrives on `tailscale0` and isn't touched.

【P510 Immich · SSH】
```bash
sudo nft -c -f /etc/nftables.d/docker-guard.nft && sudo nft -f /etc/nftables.d/docker-guard.nft
sudo nft list table inet docker_guard        # the drop counter proves it works
# rollback:
sudo nft delete table inet docker_guard
```
- To survive reboots, load it from a small systemd unit. **Don't** enable the stock `nftables.service`: Ubuntu's default config starts with `flush ruleset`, which wipes Docker's and UFW's rules.
- **IPv6 is `UNVERIFIED`, and that's a real gap:** routers don't NAT it, so "no port-forward" doesn't cover it. Check that the router's IPv6 firewall blocks inbound, and test port 2283 and 22 from cellular with Tailscale off.

### Network segmentation
| VLAN | Holds | May reach |
|---|---|---|
| Servers | Lab machines | Internet |
| Main | Family PCs and phones | Servers (chosen ports), internet |
| Cameras / IoT | Cameras, Echo Dot | Recorder only, no internet for cameras |
| Guest | Visitors | Internet only |

**Mandatory before cameras.** Needs a managed switch and a router that supports VLANs. Both `UNVERIFIED`.

---

## IaC and GitOps target
| Tool | Owns |
|---|---|
| Terraform | Proxmox VMs/LXCs, Tailscale ACLs, DNS, firewall rules |
| Ansible | Everything inside a host |
| ArgoCD or Flux | Everything inside k3s. `git push` is the only way anything changes |
| SOPS + age, or External Secrets | Secrets. Never plaintext in git |

```
home-ops/
├── terraform/      # VMs, ACLs, DNS
├── ansible/        # host config, hardening
├── kubernetes/     # what ArgoCD/Flux syncs
├── monitoring/     # alerts.yml + alerts_test.yml
├── backup/         # backup + restore-test scripts
├── docs/           # this folder
└── .sops.yaml
```
Terraform **state files contain secrets**: keep them out of git too.

## CI
Runs on every PR. GitHub Actions now, Gitea Actions later (compatible syntax).
```yaml
name: checks
on: [pull_request]
jobs:
  alert-rules:
    runs-on: ubuntu-latest
    container: {image: "prom/prometheus:latest", options: "--user root --entrypoint /bin/sh"}
    steps:
      - uses: actions/checkout@v4
      - run: cd monitoring && promtool check rules alerts.yml && promtool test rules alerts_test.yml
  no-private-data:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: bash scripts/check-private.sh
  secrets:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with: {fetch-depth: 0}
      - uses: gitleaks/gitleaks-action@v2
```
`scripts/check-private.sh` enforces the security rule at the top of this repo:
```bash
#!/usr/bin/env bash
# Fails if a tracked text file holds a private/Tailscale IP or a MAC address.
set -u
o='(25[0-5]|2[0-4][0-9]|1?[0-9]?[0-9])'
ip="\\b(192\\.168\\.$o\\.$o|10\\.$o\\.$o\\.$o|172\\.(1[6-9]|2[0-9]|3[01])\\.$o\\.$o|100\\.(6[4-9]|[7-9][0-9]|1[01][0-9]|12[0-7])\\.$o\\.$o)\\b"
mac='\b([0-9A-Fa-f]{2}:){5}[0-9A-Fa-f]{2}\b'
hits=$(git grep -nIE "$ip|$mac" -- . | grep -v '100\.64\.0\.0/10')
if [ -n "$hits" ]; then echo "$hits"; echo "Private data found"; exit 1; fi
echo clean
```
**The restore test is CI too**, but it runs on a schedule on the Immich box, because a cloud runner should never hold the photo backup keys. Its result reaches Prometheus, so a failure pages you the same way.

## AI serving (last step)
HAMi slices one GPU across chat, embeddings, STT and OCR. Kaito deploys models. llm-d does cache-aware routing, which only pays off with multiple replicas. On 8GB cards, small models sharing a GPU is the realistic showcase.

## Compliance note: the demo Immich
The cousin's Immich instance holds **fake/demo data only**. No real patient data, ever.

| Rule | Why |
|---|---|
| Separate instance, separate database, separate disk path | A bug or leak in one can't reach the other |
| No shared Tailscale ACLs: its users see that one port and nothing else | Least privilege |
| "DEMO DATA" banner in the UI | Nobody uploads something real by mistake |
| This note lives in the repo | The boundary is a written decision, not a memory |

**Why:** real patient data is regulated under HIPAA, which means a signed business associate agreement, risk analysis, audit logs and breach procedures. A home lab has none of them. If the need ever becomes real, the answer is a provider that signs a BAA, not this hardware.
