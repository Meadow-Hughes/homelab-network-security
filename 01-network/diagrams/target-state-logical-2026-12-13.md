# Target state: logical network (diagram 2)

Updated 2026-12-13. Shows the network after segmentation, VLAN carry-through, the Lab VM and the Metasploitable 2 exercise VM. Compare against `00-audit/diagrams/current-state.md`, which is the before-segmentation design.

```mermaid
flowchart TB
  subgraph HOUSE["House network (not mine)"]
    ISP["ISP"] --> HR["House router\n192.168.20.0/24"]
  end

  HR -. "wlan1, station mode\n(double NAT)" .-> R

  subgraph ROUTER["MikroTik hAP ac2"]
    R["Router"]
    R --- WLAN2["wlan2 (admin SSID)\nbridge, default-forwarding=no"]
    R --- WLAN3["wlan3 (Other SSID)\n192.168.40.1/24, own DHCP"]
    R --- E3["ether3 trunk\nVLAN 10 + VLAN 20"]
  end

  WLAN2 --> ADMIN["Admin\n192.168.88.0/24\nLaptop-1 (MonsterMash) .244"]
  WLAN3 --> OTHER["Other\n192.168.40.0/24\niPhone, Laptop-2\nDNS: Pi-hole only"]

  E3 --> SW["TL-SG105E switch"]

  subgraph SWITCH["Switch ports"]
    SW --- P1["Port 1: trunk to router\n(mirrored to Port 4)"]
    SW --- P2["Port 2: trunk to Proxmox\nVLAN 10 untagged, VLAN 20 tagged"]
    SW --- P4["Port 4: mirror of Port 1\n-> Suricata USB NIC"]
    SW --- P3["Port 3, 5: spare"]
  end

  P2 --> PVE["Proxmox VE (M920q)"]

  subgraph SERVICES["Services — VLAN 10, 192.168.10.0/24"]
    PIHOLE["Pi-hole (CT100)\n.100 — static"]
    DOCKER["docker-host (VM101)\n.98 — CrowdSec, NetAlertX"]
    SURICATA["Suricata (VM102)\n.102"]
    SWMGMT[".254 — switch mgmt"]
  end

  subgraph LAB["Lab — VLAN 20, 192.168.30.0/24"]
    LABTEST["lab-test (VM103)\n.11 — Alpine"]
    MSF["Metasploitable 2 (VM104)\n.50 — fixed lease, no start-at-boot"]
  end

  PVE --> SERVICES
  PVE --> LAB

  P4 -.->|"mirrored traffic"| SURICATA

  ADMIN -- "allowed: DNS, 22/80/443/3000/8006/20211 to Services" --> SERVICES
  ADMIN -- "allowed: any, to Lab" --> LAB
  OTHER -- "DNS only" --> PIHOLE
  LAB -. "blocked: private ranges\n(except Pi-hole DNS)" .-x SERVICES
  LAB -. "blocked: private ranges" .-x ADMIN
  OTHER -. "blocked: private ranges" .-x SERVICES
  SERVICES -. "blocked: private ranges" .-x LAB
  MSF -. "blocked: anything outside\n192.168.30.0/24" .-x HOUSE
```

Notes:
- `lab-test` and Metasploitable 2 share VLAN 20 and the same Proxmox virtual bridge. Traffic between them never reaches the switch or the router (see diagram 4).
- The Metasploitable 2 egress block is a second, separate rule on top of the Lab zone's normal restrictions. It also blocks Lab-to-internet for that one address, specifically.
- Router management (ports 22, 80, 443, 8291, 8728, 8729) is restricted to Admin only. This hasn't been drawn to keep the diagram readable, see `firewall-policy.md`.
