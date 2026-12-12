# Day 2 — Tower: Proxmox on the OptiPlex

## Built
- Wiped OptiPlex 5050 #2 (i5-6500, 8GB) and installed Proxmox VE, my first hypervisor
- BIOS prep: AHCI storage mode, Intel VT-x + VT-d on, power-on after outage, Wake-on-LAN
- Static IP, pinned network interface name so updates can't rename it
- Switched to the free no-subscription update repo and fully updated
- SSH key login

## P520 wrap-up
- BIOS: boots straight to Ubuntu, power-on after outage, Wake-on-LAN, virtualization on
- Reboot test + pulled the power to test outage recovery: everything came back by itself
- SSH keys, Cockpit web panel, firewall
- Started this repo

## Problems I hit
- First package update failed → Proxmox ships pointed at the paid enterprise repo. Disabled it and added the no-subscription repo
- Learned Dell OptiPlexes often ship in "RAID On" storage mode, which can hide the drive from Linux installers → set to AHCI

## What I learned
- A hypervisor turns one machine into many virtual ones, managed from a web page
- Not every box needs Ubuntu: each job has an OS built for it (Proxmox for VMs, TrueNAS for storage)

## Next
- Load movies + build Tunarr channels
- Home Assistant VM + dashboard/uptime monitoring container on the Tower
