# Day 05 — Photo server, local AI, and a media player

Big day. Got a bunch of the lab actually usable instead of just "running."

## Gaming PC — storage fix + rebuild
- Swapped the PSU and rewired, then it wouldn't boot right — turned out a drive just wasn't showing in the boot list after the rewire.
- Added a fast NVMe SSD and **cloned my whole Windows install onto it** (apps, games, settings — everything, no reinstall).
- Booted clean off the new SSD. Kept the old drive as a backup copy for now. One Windows, more space. Done.

## Local AI — "Kobai"
- Running a fully offline, private local model on the gaming PC with Ollama.
- Tuned it instead of leaving defaults: bigger context window, better sampling, and a system prompt so it actually reasons step by step.
- Plan: move it onto the GPU for speed, and later add web search + file reading (RAG) so it can look things up and fact-check instead of guessing.

## Media player
- Set up one of the mini boxes as a dedicated player — wiped it to Debian, locked it into kiosk mode so it boots straight into the media server full screen, like a Roku.
- Made a separate TV-only user on the media server so the player can't change anything, just watch.
- Hit a fake "overheat" shutdown from a buggy temp sensor on that hardware — disabled the bad sensor reading, boots fine now.

## Photo server (Immich)
- Took a spare ThinkStation, wiped it to Ubuntu Server, installed Docker.
- Stood up **Immich** — my own private Google Photos. Phone backs up straight to my own hardware, nothing going to any company.
- Running on its own box so it's not fighting the media server for resources.
- Next: moving the photo library onto a dedicated 2-drive enclosure once I track down the right cable, so photos live on mirrored/backed-up storage instead of the system disk.

## Hardware plan (so I stop guessing)
Worked out which machine does what, based on RAM:
- **8GB boxes** → one focused job each (media, photos). Not for heavy stuff.
- **16GB box + GPU** → daily AI driver.
- **Big 64GB server** → the heavy lifting: AI at scale, a pentest/CTF lab, 24/7 agents. Already has the RAM, so no need to buy more.
- **Hypervisor box** → home for all the small always-on stuff as lightweight containers (bots, small web apps, agents).

## Still open
- Find the right cable for the photo-storage enclosure, then migrate the library onto it.
- Put the local AI on the GPU + add web search/RAG.
- Light containers for the smaller projects.

## Lesson of the day
8GB machines should each do ONE thing well. Spreading one role per box is the right design, not a limitation. Save the big-RAM server for the big jobs.
