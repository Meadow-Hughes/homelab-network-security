# VLAN 20 tagged on switch port 2

Date: 2026-12-07

## Change
Added switch port 2 to VLAN 20 as tagged, so Proxmox can carry the Lab VLAN to VMs.
Port 2 is still untagged in VLAN 10 and its PVID is still 10. No other port or VLAN was changedduring this.

## Before (802.1Q VLAN page)
- VLAN 10: port 1 tagged, port 2 untagged
- VLAN 20: port 1 tagged, port 3 untagged

## After (802.1Q VLAN page)
- VLAN 10: port 1 tagged, port 2 untagged
- VLAN 20: port 1 tagged, port 2 tagged, port 3 untagged

## Checks after the change
- Proxmox web UI (https://192.168.10.253:8006) opened from the laptop: works
- nslookup example.com 192.168.10.100 (Pi-hole): works

## Backup
Switch config saved before the change (kept outside the repo folder).
