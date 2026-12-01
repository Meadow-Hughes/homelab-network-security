# Findings register

| ID | Layer | Finding | Evidence | Risk | Fix | Status |
|---|---|---|---|---|---|---|
| F-001 | Router | Invalid NAT rule for `wlan2` (slave interface) | `firewall-nat` | Low | Remove rule | Open |
| F-002 | Router | Redundant `wlan1` masquerade rule, covered by the WAN-list rule | `firewall-nat` | Low | Confirm `wlan1` is in WAN, then remove | Open |
| F-003 | Router | Firewall is stock defaults: no filtering between internal networks, so Lab can reach Trusted, Wi-Fi and the router | `firewall-filter` | High | Lab isolation rules (Week 2) | Open |
| F-004 | Router | DHCP gives clients `1.1.1.1` as well as Pi-hole, so clients can bypass filtering | `dhcp-networks` | Medium | Decide: keep as fallback or remove | Open |
| F-005 | Switch | Switch management IP is a dynamic lease (`.254`) | `dhcp-leases` | Low | Static lease or static IP on the switch | Open |
| F-006 | Router | Only the default `admin` account exists, with full rights | `users` | Medium | Create a named admin, disable `admin` | Open |
| F-007 | Router | `wlan1` uplink dropped 35 times since 6 Nov | `interfaces` | Low | Monitor, consider fixing the channel | Open |
| F-008 | Router | `wlan2` uses the `default` security profile; confirm it is WPA2/3 | `wireless-wlan1` | Verify | Check profile mode only | Open |
| F-009 | Router | `vlan20-lab` is in the `LAN` list, so Lab hosts can reach the router's management services (input rule 5 only blocks non-LAN) | `interface-lists`, `firewall-filter` | High | Input drop rule for Lab, restrict services by address (Week 2) | Open |
