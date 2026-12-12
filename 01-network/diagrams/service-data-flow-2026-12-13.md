# Service and data flow (diagram 3)

2026-12-13. How DNS, detection and log data actually moves through the lab.

```mermaid
flowchart LR
  subgraph CLIENTS["All zones"]
    C1["Admin"]
    C2["Other"]
    C3["Services"]
    C4["Lab"]
  end

  C1 & C2 & C3 & C4 -->|"DNS queries"| PIHOLE["Pi-hole\n192.168.10.100"]
  PIHOLE -->|"resolver 1"| UP1["1.1.1.1\n(Cloudflare)"]
  PIHOLE -. "fallback resolver\n(router-supplied via DHCP, F-004)" .-> UP2["1.1.1.1\nsecond entry"]

  C3 -. "bypasses Pi-hole:\nNetAlertX -> resolver1.opendns.com\n(INV-01, suppressed)" .-> OPENDNS["OpenDNS"]

  subgraph MIRROR["Capture path"]
    SWPORT["Switch port 1\n(router-switch trunk)"] -->|"mirrored, port 4"| NIC["USB NIC\non Suricata VM"]
    NIC --> ENGINE["Suricata engine"]
  end

  ENGINE --> RULES["Rule sources:\nlocal.rules (1000001-1000004, 9000001)\n+ suricata-update daily 03:30"]
  RULES --> LOGS["fast.log / eve.json"]
  LOGS --> EVEBOX["EveBox\n(Docker, Suricata VM)"]

  subgraph CROWDSEC["CrowdSec pipeline, docker-host"]
    AUTHLOG["auth.log / journal"] --> PARSER["Parsers + scenarios"]
    PARSER --> DECISION["Decisions"]
    DECISION --> BOUNCER["Firewall bouncer"]
    BOUNCER --> NFT["nftables, docker-host"]
  end

  subgraph NETALERTX["NetAlertX, docker-host"]
    SCAN["Scans VLAN 10 only"] --> DEVICES["Device inventory"]
    DEVICES --> ALERTS["New-device / internet-IP alerts"]
  end
```

Notes:
- Pi-hole's own fallback to 1.1.1.1 (F-004/F-028) means any host can end up talking to Cloudflare directly if Pi-hole doesn't answer, bypassing the filtering. This is a deliberate and documented trade-off I have chosen.
- CrowdSec only watches docker-host's own logs; it has no visibility into the router, the switch, or the other VMs.
- NetAlertX scans only VLAN 10 (Services). It has never scanned Lab, so it has no inventory of `lab-test` or Metasploitable 2.
- EveBox is part of the original build (it predates this project). I read from it but haven't configured it as part of this project work.
