# Segmentation plan

Status: draft, not applied. Written 2026-12-03 after the Week 1 audit. Revised 2026-12-04: Other moved to its own subnet and SSID, because devices on one subnet can reach each other without passing through the router.

This plan covers findings F-003 and F-009 (no isolation between networks, `vlan20-lab` treated as trusted) and the router management exposure. The aim is that a compromised lab machine can't reach anything else in the house.

## Zones

| Zone | Network | Devices today | Trust |
|---|---|---|---|
| Admin | `192.168.88.0/24` (wlan2, admin SSID) | Laptop-1 | Can start connections to Services and Lab, and manage the router |
| Other | `192.168.40.0/24` (second SSID, new) | iPhone, Laptop-2 | Internet and Pi-hole DNS only |
| Services | VLAN 10, `192.168.10.0/24` | Proxmox, Pi-hole, docker-host, Suricata | Can reach the internet. Cannot start connections to Admin, Other or Lab |
| Lab | VLAN 20, `192.168.30.0/24` | Nothing yet | Untrusted. Internet and Pi-hole DNS only. Cannot reach any private addresses |

Admin and Other are separate subnets on purpose. This is because devices on one subnet talk to each other directly and never pass through the router, so a router rule can't actually separate them. The first plan put Admin and Other on `192.168.88.0/24` and relied on an address list, which would have left Laptop-2 able to reach Laptop-1 directly. Now only the admin SSID's passphrase decides who is in Admin, and only Laptop-1 has it. 

Until the second SSID exists, client isolation is the substitute: `default-forwarding=no` on `wlan2` stops Wi-Fi clients from reaching each other at the access point.

Services to Lab is deliberately not allowed. Suricata reads the mirror port, and Proxmox manages the lab VMs through its console, so neither of them need a network path. If I need to change this later, I will add a single rule for it and note down why.

## Forward chain (traffic passing through the router)

Order matters and these go before the existing final rules.

| # | From | To | Ports | Action | Why |
|---|---|---|---|---|---|
| F1 | any | any | established, related | accept | Replies to allowed connections |
| F2 | any | any | invalid | drop | |
| F3 | `192.168.88.0/24`, `192.168.40.0/24`, `192.168.30.0/24` | Pi-hole `192.168.10.100` | tcp/udp 53 | accept | DHCP hands out Pi-hole as DNS |
| F4 | `192.168.88.0/24` (Admin) | `192.168.10.0/24` | tcp 22, 80, 443, 3000, 8006, 20211 | accept | Admin access to Services (SSH, Pi-hole, dashboard, Proxmox, NetAlertX) |
| F5 | `192.168.88.0/24` (Admin) | `192.168.30.0/24` | any | accept | Admin access to the Lab |
| F6 | `192.168.30.0/24` (Lab) | private ranges | any | drop and log | Keeps a compromised lab machine off of the house network and Services |
| F7 | `192.168.10.0/24` (Services) | `192.168.88.0/24`, `192.168.40.0/24`, `192.168.30.0/24` | any | drop | Services can't start connections into other zones |
| F8 | `192.168.40.0/24` (Other) | `192.168.88.0/24`, `192.168.10.0/24`, `192.168.30.0/24` | any | drop and log | Other devices stay out of Admin, Services and Lab |
| F9 | any internal | private ranges | any | drop and log | Catch-all so nothing is accidentally open |

Internet access isn't listed because nothing blocks it. The stock firewall already allows outbound traffic, and F6 to F9 only stop private-to-private traffic. "Private ranges" means `10.0.0.0/8`, `172.16.0.0/12` and `192.168.0.0/16`. That includes the house network upstream, which is why F6 matters.

## Input chain (traffic to the router itself)

| # | From | Ports | Action | Why |
|---|---|---|---|---|
| I1 | any | established, related | accept | |
| I2 | any | invalid | drop | |
| I3 | any internal | icmp | accept | Ping and troubleshooting |
| I4 | Services | udp/tcp 53 | accept | The Proxmox host uses the router for DNS (F-028) |
| I5 | `192.168.88.0/24` (Admin) | tcp 22, 80, 8291 | accept | Router management, admin only |
| I6 | everyone else | tcp 22, 80, 443, 8291, 8728, 8729 | drop and log | Nothing else manages the router |

`vlan20-lab` also moves out of the `LAN` interface list and into a new `LAB` list. This is the actual fix for F-009. After that, I'll check that DHCP still works on VLAN 20, and add an accept for udp 67 if it doesn't.

## Order of work

1. Router backup (`.backup` and `.rsc`).
2. Substitute: turn on client isolation on `wlan2` (`default-forwarding=no`) and run the Wi-Fi client test below.
3. Create the second SSID for Other on its own subnet (`192.168.40.0/24`) with its own DHCP, then move the iPhone and Laptop-2 over.
4. Create the `LAB` interface list and move `vlan20-lab` into it.
5. Add the forward rules disabled, check the order, then enable one at a time using safe mode.
6. Add the input rules the same way, leave a second way into the router open.
7. Run the tests below and save the output as evidence.
8. Update the register (F-003, F-009) and add the target diagram.

## Tests

Run these after each stage and keep the results.

| Test | From | Expected |
|---|---|---|
| Open the Proxmox web UI at `https://192.168.10.253:8006` | Laptop-1 | Works |
| Open the router web UI | Laptop-1 | Works |
| Ping `192.168.10.253` | iPhone | Fails |
| Open the router web UI | iPhone | Fails |
| Open a test page served on Laptop-1 (`python -m http.server 8000`) | iPhone | Works before the stopgap, fails after it, and fails once the iPhone is on the Other subnet |
| Ping Laptop-1 | Laptop-2 | Fails |
| Resolve a name using Pi-hole | iPhone | Works |
| Open a website | iPhone | Works |
| Ping `192.168.10.253`, `192.168.88.244` and the house router | Lab VM | All fail |
| Resolve a name using Pi-hole | Lab VM | Works |
| Open a website | Lab VM | Works |
| Ping the Lab VM | Proxmox host or docker-host | Fails |
| Ping the Lab VM | Laptop-1 | Works |
| DHCP lease on VLAN 20 | Lab VM | Gets an address |

## Not covered here

- Management over plain HTTP (F-013) is handled separately. These rules limit who can reach it, not how it is encrypted.
- The Pi-hole, docker-host and Suricata hosts still allow SSH passwords (F-032). This is a host hardening step and not a network one, so not covered here.
