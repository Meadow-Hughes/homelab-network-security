
# Homelab network security

This repository documents the work I've done on my home network, starting with an initial audit and gradually building out VLAN segmentation, firewall rules, network monitoring and intrusion detection.

## Layout

- `00-audit/` — initial audit: device inventory, findings register, sanitised command output as evidence.
- `01-network/` — diagrams, firewall policy, testing and reasoning, as well as the management-hardening changes.
- `02-suricata/` — detection rules, test cases for each one, and individual alert investigations.
- `03-other-services/` — Pi-hole, CrowdSec, NetAlertX notes, plus one end-to-end incident report.
- `04-packet-analysis/` — ten protocol captures: DNS, DHCP, ARP, TCP handshake and retransmission, TLS, ICMP, HTTP, 802.1Q tagging, and a port scan. Each with the pcap, supporting screenshots and writeups.

## Architecture

Five zones each segmented by VLAN and firewall policy:

| Zone | Subnet | What's on it |
|---|---|---|
| Admin | 192.168.88.0/24 | The laptop I admin everything from |
| Other | 192.168.40.0/24 | Guest Wi-Fi, other household devices |
| Services | 192.168.10.0/24 | Proxmox, Pi-hole, docker-host, the Suricata VM |
| Lab | 192.168.30.0/24 | Test VMs, including a deliberately vulnerable VM (Metasploitable 2) with an extra layer of isolation on top of the Lab zone's own rules |
| Internet | — | No inbound access and no port forwards |

Decisions and reasoning are in `01-network/firewall-policy.md` and tests in `01-network/test-results.md`. Current layout is diagrammed in `01-network/diagrams/`.

## Known limitations

- Suricata has two blind spots I've confirmed. The traffic between two VMs on the same VLAN never reaches the mirrored switch port, and Wi-Fi devices' internet traffic never crosses the switch at all. See `02-suricata/test-cases.md` TC-07 and `01-network/diagrams/traffic-visibility-2026-12-13.md`.
- CrowdSec's firewall bouncer has never actually been proven to enforce a ban. When I tried to test it, OpenSSH's per-source penalty system intercepted the brute-force attempt first. Writeup in `03-other-services/incident-ssh-bruteforce-2026-12-16.md`.
- The findings register (`00-audit/findings-register.md`) still has open items. Not everything found got fixed, as some are low priority and some are trade-offs I'm accepting for now.

## Tools

Proxmox, Suricata, Pi-hole, CrowdSec, NetAlertX, Docker, Wireshark, Metasploit, a Metasploitable 2 VM, a MikroTik hAP ac2, a TP-Link TL-SG105E.

## Notes
- Passwords, keys, public IP addresses and backups are excluded from the repository. Configuration files and diagnostic output are sanitised before committing.
- Packet captures are reviewed for sensitive information before being committed.
- This a personal learning and experimentation environment only, not a production network.
