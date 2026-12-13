# Firewall policy

What each zone is allowed to reach, and my reasoning behind the rules.
## Zones
| Zone | Subnet | What's on it |
|---|---|---|
| Admin | 192.168.88.0/24 | Laptop-1 (MonsterMash) - the only device I use to admin the lab |
| Other | 192.168.40.0/24 | iPhone, and a second laptop |
| Services | 192.168.10.0/24 | Proxmox, Pi-hole, docker-host, the Suricata VM, and the switch's own management address |
| Lab | 192.168.30.0/24 | `lab-test`, and Metasploitable 2 (which has an extra rule on top of it) |
| Internet | — | everything past the house router |

## Decisions
| From → To | Decision | Reason | Rule |
|---|---|---|---|
| Admin → Services | Allow, specific ports only (22, 80, 443, 3000, 8006, 20211) | I need access to SSH and the services web UIs to admin things | `seg: admin to services` |
| Admin → Lab | Allow, everything | Lab exists for me to attack and test from Admin | `seg: admin to lab` |
| Admin → Other | Allow | I have not written a rule for this direction yet, so it is Allow for now | none |
| Other → Admin | Deny | Admin's subnet (192.168.88.0/24) falls inside the `rfc1918` address list that `seg: other to private ranges` drops against, so it is covered without having a dedicated rule | `seg: other to private ranges` |
| Admin → router management | Allow (SSH, Winbox, API, HTTP/S) | Only Admin should ever configure the router | `seg: router management from admin only` (input chain) |
| Other → Services, Lab, Admin | Deny | Other is for guests and devices I don't admin; it should only get internet and DNS | `seg: other to private ranges` |
| Services → Lab, Admin, Other | Deny | Services hosts (Pi-hole, Proxmox, etc.) have no reason to initiate connections anywhere else internally | `seg: services to private ranges` |
| Lab → Services, Admin, Other | Deny | Lab is for running things I don't fully trust (e.g. Metasploitable 2); it should not be able to reach anything real that may compromise my devices or my network | `seg: lab to private ranges` |
| Lab → internet | Allow | Needed for package installs, DNS, etc.| no specific rules, falls through to the default masquerade |
| Metasploitable 2 → anything outside 192.168.30.0/24, including internet | Deny | Stricter than the rest of Lab on purpose: this one VM runs known, exploitable services, so even normal Lab internet access is removed for it | `vuln: metasploitable2 no outbound` |
| Any zone → Pi-hole, port 53 | Allow | DNS has to reach Pi-hole from everywhere for filtering | `seg: DNS to Pi-hole (udp)` / `(tcp)` |
| Admin → anything private (ICMP) | Allow | I need to use ping when troubleshooting | `seg: admin ping` |
| Internet → anything | Deny | No port forwards exist (`dstnat` is empty); nothing inbound is expected | `defconf: drop all from WAN not DSTNATed` |

## How "private ranges" is enforced
Other, Services and Lab each have one rule dropping their traffic to `rfc1918`. Because Admin, Other, Services and Lab are all inside 192.168.0.0/16, one rule per source zone covers all the others at once. The trade-off is that I can't easily write an exception for one specific destination without rewriting the rule.

## Known gaps
- **Admin → Other is allowed but not deliberate.** No rule restricts it, so it falls through to the default accept. Tested: a ping from Admin to the iPhone's lease succeeded (0% loss).

## Outside exposure
Tested from my mobile data (not the house Wi-Fi) against the house router's public IP address: ports 22, 80, 443, 3000, 8006, 8291 and 20211 all closed or timed out using canyouseeme.org. This is Consistent with no `dstnat` rules existing.
