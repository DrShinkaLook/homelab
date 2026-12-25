# Day 07 — Backup timer, a 35B model at home, and a wall screen

## Photo backup that catches up
- The nightly copy ran from cron, which skips any night the server is off. My machines aren't on 24/7, so that was a real hole.
- Replaced it with a systemd timer that's set to catch up after a missed night, and ran it once by hand: success.
- Checked that Immich's database dumps sit inside the folder that gets copied. They do.
- **Not proven yet:** the catch-up itself, and an actual restore. Until I've restored it, it's a copy, not a backup.

## A 35B model on an 8GB graphics card
- Got Qwen4-35B-A3B running on the gaming PC with llama.cpp: **21.4 tokens a second** with a 16K context.
- It doesn't fit on the card. It's a mixture-of-experts model, so most of the experts sit in system RAM and the card handles the rest.
- Tried two splits. 36 layers in RAM gave 21.38 tok/s and 34 gave 21.62. The difference is too small to matter, so I kept 36 and the free graphics memory.
- Installed LiteLLM as a router in front of the models.

## Dashboard screen
- The OptiPlex that runs the dashboard now shows it on its own monitor. It starts full screen at power-on, under an account that can't do anything else.
- The blinking cursor for the first minute is normal. It's waiting for the dashboard container.
- Built a new wall screen, **KhD // cold aisle**: live charts over a moving server aisle. The cable lights speed up with real network traffic, and the far end glows warmer as the machines heat up.

## Decisions
- The gaming PC stays the AI machine. Moving the model to an 8GB server would make it worse, not better ([ADR-006](../docs/ADR-006-immich-p510-gpu.md)).
- No paid cloud backup for now. Next best is a free copy on a second PC I already own.

## Next
- Restore test
- Close the gap where Docker's ports skip the firewall
- Photo copy on a second PC
- Pi-hole
