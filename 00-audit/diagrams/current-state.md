# Current state (audited 2026-12-03)
 
Diagrams of the lab before any segmentation or hardening changes.
Evidence for each device is in `00-audit/evidence/`.
 
## Physical
 
```mermaid
flowchart TB
    house["House network<br>upstream router"]
    router["MikroTik hAP ac2<br>wlan1: uplink to house Wi-Fi<br>wlan2: lab SSID<br>NAT and DHCP"]
    laptop["Admin laptop<br>Wi-Fi on wlan2"]
    sw["TP-Link TL-SG105E<br>Easy Smart switch"]
    pve["Proxmox host<br>Lenovo M920q"]
    usbnic["USB NIC<br>passed through to VM 102"]
    p3["Port 3<br>VLAN 20 untagged<br>nothing connected"]
 
    house -. "Wi-Fi" .- router
    laptop -. "Wi-Fi" .- router
    router -- "ether3 to port 1<br>trunk: VLAN 10, 20" --- sw
    sw -- "port 2<br>VLAN 10" --- pve
    sw -- "port 3" --- p3
    sw -- "port 4<br>mirror of port 1" --- usbnic
    usbnic --- pve
```
 
## Logical
 
```mermaid
flowchart TB
    subgraph upstream["House network (upstream, NAT)"]
        house["Upstream router"]
    end
 
    subgraph rtr["MikroTik router (all in the LAN interface list)"]
        wan["wlan1 uplink"]
        lan["Default LAN<br>192.168.88.0/24<br>wlan2 clients"]
        v10["vlan10-trusted<br>192.168.10.0/24"]
        v20["vlan20-lab<br>192.168.30.0/24"]
    end
 
    subgraph vlan10["VLAN 10 hosts"]
        pve["Proxmox<br>192.168.10.253"]
        pihole["Pi-hole CT 100<br>192.168.10.100"]
        docker["docker-host VM 101<br>192.168.10.98<br>CrowdSec, NetAlertX, dashboard"]
        suri["Suricata VM 102<br>192.168.10.102<br>sniffs the mirror port"]
    end
 
    house --- wan
    wan --- lan
    lan --- v10
    lan --- v20
    v10 --- vlan10
    pihole -. "DNS for all networks" .- lan
 
    note["No firewall rules between the<br>internal networks (F-003, F-009)"]
    lan --- note
```
 
