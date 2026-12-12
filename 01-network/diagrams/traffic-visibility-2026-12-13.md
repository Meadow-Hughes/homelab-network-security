# Traffic visibility: what Suricata sees and doesn't (diagram 4)

2026-12-13. Suricata only sees what crosses the router-to-switch trunk (switch port 1, mirrored to port 4). Everything else is a blind spot, whether or not a firewall rule also applies does not matter.

```mermaid
flowchart TD
  subgraph SEEN["Seen by Suricata"]
    direction LR
    A1["Admin <-> Services\n(crosses router + port 1)"]
    A2["Admin <-> Lab\n(crosses router + port 1)"]
    A3["Lab <-> Services\n(crosses router + port 1,\neven when the router then drops it —\nSuricata sees the attempt first)"]
    A4["Other <-> Services (DNS)\n(crosses router + port 1)"]
  end

  subgraph BLIND["Not seen by Suricata"]
    direction LR
    B1["Lab VM <-> Lab VM\non the same Proxmox bridge\n(TC-07 / INV-05 — confirmed 2026-12-12:\nvsftpd backdoor exploited lab-test -> Metasploitable 2,\nzero alerts)"]
    B2["Admin Wi-Fi <-> internet\n(wlan2 -> wlan1 uplink,\nnever touches ether3 / port 1)"]
    B3["Other Wi-Fi <-> internet\n(wlan3 -> wlan1 uplink,\nsame reason)"]
  end

  R["Router (hAP ac2)"] --> P1["Switch port 1"]
  P1 -->|"mirrored"| P4["Switch port 4"] --> SUR["Suricata VM"]

  SEEN -.->|"all cross here"| P1
  BLIND -.->|"never reach here"| P1
```

## Why B1 happens
`lab-test` and Metasploitable 2 are both VMs on the same Proxmox host, tagged into the same VLAN (VLAN 20) on the same Linux bridge (`vmbr0`). The hypervisor switches traffic between them entirely in its own software bridge; so it may never reach the physical NIC toward the switch. A mirror port on the physical switch, even covering all of VLAN 20 would still miss this, because the packets never reach far enough. I confirmed this directly: the same vsftpd 2.3.4 exploit that reliably triggers a Suricata alert when run from Admin, produced zero alerts when run from `lab-test` against the same exact target (TC-07, INV-05).

## Why B2 and B3 happen
Both Wi-Fi SSIDs (`wlan2` for Admin and `wlan3` for Other) and the internet uplink (`wlan1`) all terminate on the router itself. Traffic from a Wi-Fi client to the internet is routed inside the router between these wireless interfaces and never goes out through `ether3` to the switch, so it never reaches the mirrored port as well. This was true before segmentation and still remains true now. Never fixed this, only documented.

## What this means in practice
Suricata's coverage is only partial; it sees everything that crosses VLANs through the router, including any attacks that the firewall then blocks. It sees nothing that stays within one VLAN on one Proxmox host, and nothing that is Wi-Fi to internet traffic. This meant that Suricata's traffic coverage for this exercise was minimal.
