# Day 06 — Remote Access + Server Hardening

Today I made my Immich photo server reachable from anywhere and locked the box down properly.

## Remote access with Tailscale
- Installed Tailscale (WireGuard mesh VPN) on the Immich server and my phone.
- No port forwarding, nothing exposed to the public internet — devices talk over a private encrypted tailnet.
- Verified it works: turned WiFi off, used cellular, and Immich loaded fine over Tailscale.
- Phone camera-roll backup confirmed active.
- TODO: enable 2FA on the account my Tailscale login uses (the identity provider), and optionally turn on "Require 2FA" in the Tailscale admin console.

## SSH hardening
- Generated an ed25519 SSH key on my main PC and copied the public key to the server.
- Verified key-based login worked BEFORE changing anything, so I couldn't lock myself out.
- Disabled password authentication and root login via a drop-in config at `/etc/ssh/sshd_config.d/00-hardening.conf`.
- Confirmed the effective settings with `sudo sshd -T` before reloading.
- Kept a session open and had physical console access as rollback the whole time.

## Firewall (UFW)
- Default deny incoming, allow outgoing.
- Allowed only: SSH (22), Immich (2283), and all traffic on the `tailscale0` interface.
- Enabled and verified with `sudo ufw status verbose`.

## Auto security updates
- Installed and enabled `unattended-upgrades` for automatic security patching.
- Applied all pending updates (kernel updated, so a reboot was required).

## Port audit
- Ran `sudo ss -tulpn` to list everything listening.
- SSH is gated by UFW. Immich's port is published by Docker, which bypasses UFW; needs its own rule.
- Postgres and Redis stay inside the Docker network, not exposed.

## Family accounts
- Created two shared Immich accounts: one for my parents (shared across both their phones) and one for my grandparents.
- Each account has its own private library; multiple phones can log into the same account and all back up into it.
- They use the LAN IP when at my place, or Tailscale from their own homes.

## Next up
- Decide on true public access for family (reverse proxy + domain) later, if the tailnet route gets annoying.
- Repeat the lightweight hardening (SSH keys + auto updates) on my other Linux boxes; skip UFW on the LAN-only machines since the router already blocks inbound. *(SUPERSEDED: every host now gets the Ansible baseline, see docs/FAANG_UPGRADES.md)*

## Notes to self
- Server reachable two ways now: LAN IP at home, Tailscale IP from anywhere. The Immich app can use the Tailscale address for both.
- Keep all real IPs, Tailscale IPs, hostnames, and usernames out of this repo — placeholders only.
