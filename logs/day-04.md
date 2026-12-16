# Day 4: TV box, lockdown + local AI

## Built
- **tv01**: wiped an old Oracle MICROS POS terminal and turned it into a Jellyfin "Roku"
  - Debian, no desktop: just `cage` + Chromium in kiosk mode, so it boots straight into Jellyfin full screen
  - auto-logs into a locked-down `kiosk` user with no admin rights; I manage it over SSH from my own user
  - the micro only plays the video, the P520's 3060 Ti does the heavy transcoding (NVENC)
- **Jellyfin `tv` user**: can watch and use Live TV, can't manage the server or delete anything
- **SSH keys** from my laptop to the P520 and tv01
- **Router**: fixed addresses for the servers so nothing moves around after a reboot
- **Proxmox**: the `apps` container now starts on boot by itself
- **Gaming PC**: new PSU + rewire, cloned Windows onto a faster NVMe SSD (no reinstall), old drive kept as a backup for now
- **Local AI test bench** on the gaming PC: Ollama splitting an uncensored (abliterated) Qwen model across two GPUs, fully offline, network access and cloud features turned off

## Problems I hit
- After the PSU swap my Windows drive vanished from the boot list. It was a legacy (BIOS/MBR) install and the board's settings reset, so turning CSM back on brought it back
- The used SSD I added still had the previous owner's Windows on it and kept stealing the boot → cloning my drive over it wiped it
- The micro shut itself down 8 seconds into every boot: "critical temperature reached". It was a fake reading from a buggy ACPI sensor, not real heat → `thermal.crt=-1` in GRUB (the CPU still has its own hardware shutoff)
- The auto-login file never got created because a multi-line paste broke in the terminal → rewrote it with one-line `printf` commands and checked each file with `cat`
- Ran a laptop command inside an SSH session by accident. Lesson: read the prompt first. `PS C:\>` is my laptop, `kobi@something` is a server

## What I learned
- Thin clients: the screen doesn't need power, the server does the work
- A kiosk should log into an account that can't change anything
- Clone > reinstall when you're moving to a bigger drive
- Always check which window you're typing in

## Next
- Turn off password logins once every device has a key
- Second micro as a 24/7 V.I.S.I.O.N wall screen
- Tunarr channels into Jellyfin Live TV
- Test the spare drives → TrueNAS Vault + Immich on the P510
- Swap the 2060 for another 3060 Ti (more VRAM for local AI)
