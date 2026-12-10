# PM-08: Power losses on 6 Nov and 8 Dec

## What broke
After the power cut on 6 Nov, part of the home lab did not come back and nothing alerted me about this.

- On docker-host, the `crowdsec` and `netalertx` containers stayed stopped. Only the dashboard container came back. The CrowdSec firewall bouncer on the VM was stuck in `activating`, with its last pull on 6 Nov.
- The Pi-hole container never got an IPv4 address and DNS filtering was down for roughly four weeks.

Neither was noticed until the audit I did on Dec 3 and 4. CrowdSec and NetAlertX were down for exactly 27 days. Nothing was alerting and browsing still worked fine.

On 8 Dec there was a second power cut. This time though, most things came back by themselves. A few did not, or they came back with problems I only found later on.

## Evidence
- docker-host: `docker ps -a` showed `crowdsec` and `netalertx` exited with code 255 and restart policy `no`. The dashboard had `unless-stopped` and was running. (`00-audit/evidence/docker-host/`)
- Pi-hole: the boot journal showed `networking.service` timing out. The container's `net0` was set to `ip=dhcp,ip6=dhcp`. (`00-audit/evidence/proxmox/pihole-boot-journal-2026-12-04.txt`, `pihole-fix-verify-2026-12-04.txt`)
- DNS kept working because the router's DHCP also hands out 1.1.1.1 CloudFlare as a second DNS server (F-004). Clients quietly used it instead of Pi-hole, so it went unnoticed.
- 8 Dec: Proxmox booted at 14:33:30. After the power cut I checked the guests - `docker-host`, `suricata` and `pihole` were running, and Pi-hole answered DNS. `crowdsec` and `netalertx` were up and the firewall bouncer was shown as `active`.

## Root cause
- The two containers had restart policy `no`, so Docker did not start them after the VM rebooted.
- Pi-hole took its address handed out from DHCP and the wait for an IPv6 address made `networking.service` time out at boot, and nothing retried after.
- Nothing monitored these services, and the fallback DNS server hid the Pi-hole failure. I also failed to check my clients during this time to notice the failure.

## Fix
- 3 Dec: restart policy `unless-stopped` set on `crowdsec` and `netalertx` - the bouncer then reconnected.
- 4 Dec: static address set in Pi-hole's container config. DNS answered straight away after reboot.
- Both fixes held on 8 Dec. The containers restarted themselves and Pi-hole answered straight away.

## What still went wrong on 8 Dec
- `lab-test` (the Lab VM) did not start. It has no start-at-boot set, by choice, because later it will hold a vulnerable machine that should not run unattended. I started it by hand manually.
- The router has no battery clock. Its log showed the wrong time until it synced back to the internet. This means log timestamps right after a power cut can't be trusted.
- The containers started six seconds after the VM booted, before it even had a DNS server. Docker gave the CrowdSec container Google's DNS servers (8.8.8.8), so its lookups skipped Pi-hole. I only found this a day later (INV-03). The same boot-order problem could also have affected anything else that needed DNS at that moment.
- I can't say how long each service took to come back as nothing was timing it.

## How to prevent it
- Done: restart policies, static Pi-hole address, Docker default DNS set to Pi-hole (`daemon.json`).
- To do: reboot docker-host and check that the containers' DNS settings still point at Pi-hole. That is the proper test for the boot-order fault.
- To do: alert when CrowdSec, the bouncer, Pi-hole or Suricata stop (F-043). This is what let both outages run unnoticed.
- To decide: keep or remove the `1.1.1.1` fallback (F-004). It keeps the house online when Pi-hole is down, but it also hid the four-week outage.
- To consider: a small UPS. But I am unlikely to purchase.
