# CrowdSec

## Log source
CrowSec currently reads `/var/log/auth.log` from `docker-host`, which is mounted into the `crowdsec` container and configured as `type: syslog` in `acquis.yaml`. No other log sources are configured at the moment, so all events being analysed come directly from this file.

## Collections, parsers, scenarios
The enabled collections are `crowdsecurity/linux`, `crowdsecurity/sshd` and `crowdsecurity/whitelist-good-actors`.

The parsers handle the raw syslog, Docker and CRI logs, as well as extracting SSH events from `auth.log`. The `dateparse-enrich` and `geoip-enrich` parsers add extra information to events, while `public-dns-allowlist` handles known public DNS addresses.

All enabled detection scenarios are focused on SSH activity. These include `ssh-bf` (brute force attempts), `ssh-cve-2024-6387` (the regreSSHion timing attack vulnerability) and other patterns such as refused connections, slow brute-force attempts and time-based brute-force activity.

## Decision lifecycle
The `profiles.yaml` file has two profiles that handle alerts in a similar way but for different IP scopes. When an alert has `remediation == true` and matches either an individual IP or an IP range, CrowdSec creates a ban decision lasting for four hours. Processing then stops, using `on_success: break`.

There are currently no notification services configured. The Slack, Splunk, HTTP and other email options are all commented out, meaning bans happen without sending a notification. To check whether anything has been blocked, I need to run `cscli decisions list`. Currently there are no active alerts or ban decisions.

## Bouncer
`firewall-bouncer` does not run inside Docker. Running `docker ps` only shows the `crowdsec`, `crowdsec-dashboard` and `netalertx` containers. It runs directly on`docker-host` as a systemd service. `systemctl status crowdsec-firewall-bouncer` confirms that it has been active since 8 Dec.

It connects to the CrowdSec API from `172.17.0.1`, which is the Docker bridge gateway address. This allows the host-level service to communicate with the API exposed by the CrowdSec container.

## Whitelist
CrowdSec ships with a default `crowdsecurity/whitelists` parser that whitelists the private IP ranges 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16) by default. This is sensible for a production environment but is not suitable for this lab, because all of the devices are using private IP addresses. Enabling this parser would mean that internal traffic could be ignored by CrowdSec.

There is also no specific whitelist entry for the Admin laptop in `profiles.yaml` or the enabled parsers. If it triggers one of the SSH detections scenarios, it will be banned. This is intentional, as I want the detection system to monitor the Admin laptop during testing rather than exempting it entirely from detection.

## Not yet tested
The main thing I still need to test is whether the entire detection and enforcement process works as to be expected.

I have not yet deliberately triggered the ssh-bf scenario yet. I will do this, later, by running a scripted brute-force attempt against `docker-host` from the `lab-test` VM, then check that `crowdsec` creates a ban decision and confirm that the firewall bouncer blocks any following connection attempts.

This will be included in the end-to-end incident report rather than documented as a separate exercise.
