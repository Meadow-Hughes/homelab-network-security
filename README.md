# homelab-network-security
Documented home lab focused on VLAN segmentation, network monitoring, intrusion detection and security analysis.

# Home Lab: Network and Security
A personal home lab built to develop practical networking, systems administration and cybersecurity skills. The lab operates isolated behind the household router, using a MikroTik hAP ac2 for network management and segmentation. Proxmox VE hosts virtual machines and Docker containers.

The lab incorporates open-source monitoring and security tools, including NetAlertX, Pi-hole, CrowdSec and Suricata. These tools are used to explore network visibility, DNS filtering, threat detection and security monitoring.

## The lab
- **Router:** MikroTik hAP ac2, connected to the house router over 2.4GHz Wi-Fi in station mode. It performs NAT through wlan1, creating a second layer of NAT between the lab and household network.
- **Switch:** TP-Link TL-SG105E (web-managed), supporting VLAN configuration and port mirroring.
- **Server:** Lenovo ThinkCentre M920q Mini PC running Proxmox VE.
- **Services:**
  - Pi-hole – DNS filtering and ad blocking.
  - Docker host running NetAlertX (network device discovery) and CrowdSec (log-based threat detection and blocking when configured).
  - Suricata IDS – monitors mirrored switch traffic, with EveBox for alert viewing and investigation.
- **Networks:** Seperate trusted, lab and Wi-Fi networks.

## What's in this repo
| Folder | Contents |
|---|---|
| `00-audit/` | Inventory, findings register and evidence (sanitised command output) |
| `01-network/` | Network diagrams, addressing and VLAN notes, firewall policies, test results and sanitised configurations |
| `02-suricata/` | Architecture notes, local rules, test cases and alert investigations |
| `03-other-services/` | Documentation for Pi-hole, CrowdSec, NetAlertX and EveBox |
| `04-packet-analysis/` | Sanitised Wireshark captures (lab traffic only) and analysis write-ups |
| `05-post-mortems/` | Reports documenting failures, root-cause analysis and resolutions |
| `templates/` | Reusable templates for reports and technical write-ups |

## Status
Audit complete, remediation not started. Diagrams of the current state are in 00-audit/diagrams/
- [x] Core lab infrastructure operational
- [x] Audit of router, switch, Proxmox and services
- [ ] Network diagrams
- [ ] Lab VLAN isolation and firewall rules, with verification tests
- [ ] Local Suricata rules and test cases
- [ ] Packet analysis write-ups
- [ ] Post-mortems

## Notes
- Passwords, keys, public IP addresses and backups are excluded from the repository. Configuration files and diagnostic output are sanitised before committing.
- Packet captures are reviewed for sensitive information before being committed.
- This a personal learning and experimentation environment only, not a production network.
