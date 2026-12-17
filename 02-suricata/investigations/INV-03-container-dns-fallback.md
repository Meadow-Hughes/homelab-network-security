# INV-03: CrowdSec container sending DNS to 8.8.8.8

## Detected
2026-12-09, in `fast.log` on the Suricata VM. Rule 1000003 (DNS query not sent to Pi-hole) alerted on docker-host (192.168.10.98) sending DNS to 8.8.8.8, alongside the OpenDNS lookups covered in INV-01.

## Summary
The CrowdSec container was using Google's DNS servers (8.8.8.8 and 8.8.4.4) instead of Pi-hole. Docker writes a container's DNS settings when the container starts up. After the power cut, the containers started six seconds after the VM booted (before the VM had it's DNS server) so Docker used its built-in default instead. I set Pi-hole as the Docker default and restarted Docker. The reboot test is not done yet.

## Timeline
- 2026-12-08, 14:33:55: docker-host boots after the power cut.
- 2026-12-08, 14:34:01: `crowdsec`, `netalertx` and `crowdsec-dashboard` start, six seconds later.
- 2026-12-09, 17:05 to 21:35: alerts for docker-host to 8.8.8.8. This was including at 17:05:02, 17:32:41, 17:35:02, 21:05:02 and 21:35:02. The last one was at 21:35:02.
- 2026-12-09, 21:02:50: capture on docker-host shows the container making the queries.
- 2026-12-09, about 21:20: `resolv.conf` inside each container checked (see Evidence).
- 2026-12-10, about 14:01: `daemon.json` created and Docker restarted.
- 2026-12-10, afternoon: ten minute capture for traffic going to 8.8.8.8, nothing printed.

## Evidence
Capture on docker-host, 2026-12-09 21:02:50. The query leaves the container on `veth`/`docker0` and then leaves the VM on `ens18` after NAT:

    veth3c7fbf8 P   IP 172.x.x.x.60733 > 8.8.8.8.53: 28670+ [1au] AAAA? api.crowdsec.net.
    docker0 In      IP 172.x.x.x.60733 > 8.8.8.8.53: 28670+ [1au] AAAA? api.crowdsec.net.
    ens18 Out       IP 192.168.10.98.60733 > 8.8.8.8.53: 28670+ [1au] AAAA? api.crowdsec.net.

`resolv.conf` inside `crowdsec` before the change:

    nameserver 8.8.8.8
    nameserver 8.8.4.4
    # Based on host file: '/etc/resolv.conf' (legacy)
    # Used default nameservers.

`netalertx` (host networking) had no `nameserver` line at all. `crowdsec-dashboard` showed "NO EXTERNAL NAMESERVERS DEFINED". The VM's own `resolv.conf` (written by dhcpcd) lists Pi-hole and 1.1.1.1.

Container start times and VM boot time are all in `00-audit/evidence/docker-host/docker-dns-fix-2026-12-10.txt`, with the before and after output.

## Source and destination
- Source: CrowdSec container (bridge network), leaving the VM as 192.168.10.98.
- Destination: 8.8.8.8, UDP 53. Name asked for was `api.crowdsec.net`.

## Classification
Misconfiguration.

## Impact
- Pi-hole did not see or filter these lookups.
- It happens after any reboot or power cut where Docker starts before the VM has DNS.

## Response
- Created `/etc/docker/daemon.json`:

      { "dns": ["192.168.10.100"] }

- Restarted Docker, and all three containers came back (`docker ps`).
- After the change, `resolv.conf` in `crowdsec` and `netalertx` lists only 192.168.10.100.
- The firewall bouncer and the dashboard both pulled from the CrowdSec API after the restart (`cscli bouncers list`).
- Ten minute capture for UDP port 53 to 8.8.8.8, nothing printed.

## Tuning or prevention
- Not proven by the capture alone. Alerts for 8.8.8.8 had already stopped at 21:35 the evening before the change, for a reason I have not found yet, so the lack of noise in `fast.log` is not evidence the fix actually worked.
- Still to do: reboot docker-host and check `resolv.conf` in each container again. The original fault was a boot race, so a restart of the Docker service does not fully test it.
- Not explained: docker-host also sent a large number of reverse lookups (for 192.168.10.1, .102 and .253) and `resolver1.opendns.com` lookups to outside DNS resolvers. NetAlertX looks to be the most likely source for this, but I did not confirm it. 
- Pi-hole is the only DNS server for the containers now. If it is down when they start, they have no DNS until it is back up.
