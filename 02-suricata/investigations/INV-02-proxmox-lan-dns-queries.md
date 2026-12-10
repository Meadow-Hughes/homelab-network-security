# INV-02: Proxmox DNS queries to 1.1.1.1

## Detected
2026-12-08, 19:42:49, in `fast.log` on the Suricata VM. It was the first alert from rule 1000003 (DNS query not sent to Pi-hole) for Proxmox (192.168.10.253). The rule was new that evening, so earlier occurrences of it were not recorded.

## Summary
Roughly every 30 minutes, Proxmox sent out a pair of DNS queries straight to Cloudflare (1.1.1.1) instead of Pi-hole. The only name in the queries was the bare word `lan` (record types SOA and NS), and Cloudflare answered NXDOMAIN. The pattern stopped after 22:19 on 2026-12-09. I did not find out which process sends it, but the risk is low: nothing sensitive was in the queries. The cause of this is unresolved and I am giving it a low priority for now.

## Timeline
- 2026-11-06, 21:15: `/etc/resolv.conf` on Proxmox last written. It lists Pi-hole (192.168.10.100) first and 1.1.1.1 second. The node DNS setting in Proxmox also says the same.
- 2026-12-08, 14:33: Proxmox boots after the power cut.
- 2026-12-08, 19:42:49: first alert. The pairs then repeat every 30 minutes and 40 seconds or so (19:42, 20:13, 20:44, etc, etc.).
- 2026-12-09, 18:26: test from Proxmox, `getent hosts lan`. Pi-hole answered NXDOMAIN and the host did not ask 1.1.1.1 - so this is not the normal DNS resolver fallback.
- 2026-12-09, 20:50: added a logging rule on Proxmox for outgoing UDP port 53 to 1.1.1.1, and recording the user ID that sent it.
- 2026-12-09, 21:18:08: capture on `vmbr0` showed 1.1.1.1 replying NXDOMAIN to `SOA? lan.` and `NS? lan.`.
- 2026-12-09, 21:48 and 22:19: two more hits. The logging rule did not record any of the three hits after it was added.
- 2026-12-09, 22:19:35: last alert and no more hits since.
- 2026-12-10, 14:11:56: test packet from the Proxmox host to 1.1.1.1:53. The logging rule recorded it with user ID 0, so the rule works.
- 2026-12-10, about 14:34 to 14:59: capture on `vmbr0` for a hit that should have been due, but none came.

## Evidence
First alerts (two packets 30ms apart from the same source port)

    12/08/2026-19:42:49.144528  [**] [1:1000003:1] LOCAL DNS query not sent to Pi-hole [**] [Classification: Potential Corporate Privacy Violation] [Priority: 1] {UDP} 192.168.10.253:40117 -> 1.1.1.1:53
    12/08/2026-19:42:49.174439  ... {UDP} 192.168.10.253:40117 -> 1.1.1.1:53

Names queried from 192.168.10.253 to 1.1.1.1, counted from `eve.json`: `lan` 224 times and the empty name (DNS root) 112 times.

Capture on Proxmox, 2026-12-09 21:18:08 (replies from 1.1.1.1):

    1.1.1.1.53 > 192.168.10.253.28890: 9433 NXDomain q: SOA? lan. 0/1/0
    1.1.1.1.53 > 192.168.10.253.28890: 3122 NXDomain q: NS? lan. 0/1/0

Test packet logged by the Proxmox logging rule (the user ID is the sender):

    dns1111 IN= OUT=vmbr0 SRC=192.168.10.253 DST=1.1.1.1 PROTO=UDP SPT=44609 DPT=53 UID=0 GID=0

## Source and destination
- Source: Proxmox address 192.168.10.253 (VLAN 10).
- Destination: 1.1.1.1, UDP 53.

## Classification
Unresolved and low risk. It bypassed Pi-hole, but the only name sent was `lan`.

## Impact
- The queries skipped Pi-hole's filtering and logging.
- The only thing sent outside was a bare local-style name, which says nothing about the network.

## Response
- Checked the DNS settings. `resolv.conf` and the Proxmox DNS setting which both list Pi-hole, then 1.1.1.1. Written up in finding F-028, which had wrongly said the host used the router.
- Ruled out the normal fallback. Pi-hole answers `lan` itself, and `resolv.conf` has no rotate option.
- Ruled out a timer being the culpit. `systemctl list-timers` showed ten timers but none every 30 minutes. `grep -rIlw lan /etc` found only `/etc/services`.
- The logging rule did not see three hits, and it does see a packet sent by the host itself. So the queries don't seem to be sent by the host's own network stack, although they did carry its address. I could not capture the source MAC address to confirm, because the pattern stopped before the capture caught one.
- Did not add a suppression and the alert stays visible.

## Tuning or prevention
- If it returns, capture one hit with `tcpdump -nei vmbr0` and compare the source MAC with the Proxmox host and each guest.
- Not resolved: what/who sent the queries, and why they stopped.
