# Switch audit: TL-SG105E

Audit date: 2026-12-01 to 2026-12-03 | Management: http://192.168.10.254 (HTTP only)

## System
| Item | Value |
|---|---|
| Hardware / firmware | TL-SG105E 5.0, 1.0.0 Build 20250710 Rel.71066 |
| IP setting | DHCP enabled; 192.168.10.254/24, gateway 192.168.10.1 |
| Accounts | admin1 |
| Loop prevention | Enabled |
| IGMP snooping | Enabled, report suppression disabled, no groups listed |

## Ports
| Port | Role | Status | Speed (actual) |
|---|---|---|---|
| 1 | Trunk to router (ether3) | Enabled | 1000M full |
| 2 | Proxmox host | Enabled | 1000M full |
| 3 | Lab | Enabled | Link down |
| 4 | Mirror (Suricata NIC) | Enabled | 1000M full |
| 5 | Spare | Enabled | Link down |

Flow control: off on all ports.

## 802.1Q VLANs (T = tagged, U = untagged, - = not a member)
| VLAN | Name | P1 | P2 | P3 | P4 | P5 |
|---|---|---|---|---|---|---|
| 1 | Default | U | U | U | U | U |
| 10 | Trusted | T | U | - | - | - |
| 20 | Lab | T | - | U | - | - |

## PVID
| Port | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| PVID | 1 | 10 | 20 | 1 | 1 |

VLAN 20 is not yet tagged on port 2 (needed for VMs on the Lab VLAN; Week 2).

## Port mirror
Enabled. Mirroring port: 4. Mirrored: port 1, ingress and egress.

## Storm control
All ports: enabled, unknown-unicast, multicast and broadcast.
Rate: 128 kbit/s on all ports at audit start. Port 1 changed on 2026-12-02 (see Changes).

## Port statistics and the bad-frame investigation (F-010)
- Port 1 reported 224,741 bad received frames over weeks of uptime; port 4 showed an almost identical count.
- After clearing: 46/72, 302/475, 39/62 (bad/good on port 1), with port 4 matching each time. Bad per good frame was about 0.64.
- Router `ether3`: 0 FCS, alignment, fragment, short or long errors. Mirror NIC: 0 CRC, length or frame errors. So the frames don't look malformed.
- After raising port 1 to 9984 kbit/s: 601 bad / 7,375 good (about 0.08).

| Run | Rate | Minutes | P1 Rx good | P1 Rx bad | Bad ÷ good | P4 Rx bad |
|---|---|---|---|---|---|---|
| A1 | 9984 | ~10 | 465 | 319 | 0.69 | 319 |
| B1 | 128 | ~10 | 336 | 196 | 0.58 | 196 |
| A2 | 9984 | ~10 | 336 | 201 | 0.60 | 201 |
| B2 | 128 | ~10 | 321 | 179 | 0.56 | 179 |

Conclusion: the bad-frame count is independent of the storm-control rate (the 9984 runs were not lower), so storm control is ruled out. 
The count is a steady background, with 0 errors seen on the router `ether3` and the mirror NIC and no functional impact. 
The earlier fall in the ratio (0.64 to 0.08) was due to higher good-frame traffic in that window, not the rate change. Source unidentified.

## Changes made during the audit
| Date | Change | Reason | How to undo |
|---|---|---|---|
| 2026-12-02 | Port 1 storm control 128 → 9984 kbit/s | F-010 test | Storm Control, tick port 1, set 128 |
| 2026-12-03 | Port 1 restored to 128 kbit/s | A/B test finished; no benefit | n/a (net change: none) |

## Related findings
F-005, F-010, F-011, F-012, F-013 (see `findings-register.md`). Mirror NIC fix: F-015.

## Evidence
Screenshots in this folder: VLAN, PVID, IP setting, port mirror, port setting, port statistics, IGMP snooping, storm control, A/B runs.
