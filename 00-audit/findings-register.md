# Findings register

| ID | Layer | Finding | Evidence | Risk | Fix | Status |
|---|---|---|---|---|---|---|
| F-001 | Router | Invalid NAT rule for `wlan2` (slave interface) | `router/firewall-nat` | Low | Remove rule | Open |
| F-002 | Router | Redundant `wlan1` masquerade rule, covered by the WAN-list rule | `router/firewall-nat` | Low | Confirm `wlan1` is in WAN, then remove | Open |
| F-003 | Router | Firewall is stock defaults: no filtering between internal networks, so Lab can reach Trusted, Wi-Fi and the router | `router/firewall-filter` | High | Lab isolation rules (Week 2) | Open |
| F-004 | Router | DHCP gives clients `1.1.1.1` as well as Pi-hole, so clients can bypass filtering | `router/dhcp-networks` | Medium | Decide: keep as fallback or remove | Open |
| F-005 | Switch | Switch management IP is a dynamic lease (`.254`); DHCP is enabled on the switch | `router/dhcp-leases`, `switch/ip-setting` | Low | Static lease on the router or static IP on the switch | Open |
| F-006 | Router | Only the default `admin` account exists, with full rights | `router/users` | Medium | Create a named admin, disable `admin` | Open |
| F-007 | Router | `wlan1` uplink dropped 35 times since 6 Nov | `router/interfaces` | Low | Monitor, consider fixing the channel | Open |
| F-008 | Router | `wlan2` uses the `default` security profile; confirm it is WPA2/3 | `router/wireless-wlan1` | Verify | Check profile mode only | Open |
| F-009 | Router | `vlan20-lab` is in the `LAN` list, so Lab hosts can reach the router's management services (input rule 5 only blocks non-LAN) | `router/interface-lists`, `router/firewall-filter` | High | Input drop rule for Lab, restrict services by address (Week 2) | Open |
| F-010 | Switch | Port 1 reports a steady background of "bad" received frames (~180–320 per 10 min, ~0.6 per good frame); port 4 shows an identical count. Router `ether3` shows 0 FCS, alignment, fragment, short or long errors and the mirror NIC shows 0 CRC, length or frame errors, so the frames are unlikely to be malformed. A timed A/B test ruled out storm control (9984 kbit/s: 319 and 201 bad; 128 kbit/s: 196 and 179 bad). No functional impact observed. Source unidentified. | `switch/port-statistics`, `switch/switch-ab-*`, `router/ether3-stats` | Low | Optionally identify with a capture of non-IP frames on the mirror NIC; otherwise accept as a counter artefact | Open (low priority) |
| F-011 | Switch | Storm control is on at 128 kbit/s for all ports and storm types. Port 1 was tested at 9984 kbit/s with no change to the bad-frame counts, and restored to 128 on 2026-12-03. No evidence of legitimate traffic being dropped | `switch/storm-control` | Low | Leave as the loop defence; raise only if broadcast or multicast symptoms appear | Accepted |
| F-012 | Switch | All ports are untagged members of VLAN 1, including the spare port 5 | `switch/802.1q-vlan` | Medium | Disable port 5 now; clean up VLAN 1 membership in Week 2 | Open |
| F-013 | Switch | Management is HTTP only, with no SSH, HTTPS or syslog | model limitation | Low | Manage only from VLAN 10; note as a limitation | Open |
| F-014 | Network | 2.24M broadcast frames reached the router on `ether3` in ~25 days (~93% of frames received), nearly all 64 bytes. Consistent with ARP scanning by NetAlertX | `router/ether3-stats` | Low | Confirm the source and scan interval; consider lengthening it | Open |
| F-015 | Suricata | Mirror NIC transmitted 1,244 frames on a passive port. IPv6 disabled on the NIC; TX count unchanged afterwards and no address is configured | | Low | Confirm the setting survives the next reboot | Fixed (verify after reboot) |
| F-016 | Suricata | `ens18` shows 2.2M RX drops of 2.6M packets with 0 errors; frame types not yet identified | | Info | Identify with tcpdump on non-ARP, non-IP frames | Open |

