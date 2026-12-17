# INV-01: External IP lookup from docker-host

## Detected
2026-12-07, in `fast.log` on the Suricata VM. It was the most frequent alert with 530 in the current `fast.log`.

## Summary
Suricata alerted every five minutes on a DNS lookup for `myip.opendns.com` from docker-host (192.168.10.98) to OpenDNS (208.67.222.222). The source is NetAlertX's Internet IP check, which uses that lookup to find the network's public address. This is expected behaviour, so I suppressed the alert for that host and signature and left it on for everything else, so that these benign alerts would not hide potential real alerts for threats.

## Timeline
- 2026-11-06: NetAlertX stops after a power loss and stays down until 2026-12-03. The weekly `fast.log` archives for mid and late November are about 1 KB each (compressed).
- 2026-12-03: NetAlertX restarted and the alerts start again.
- 2026-12-07, 17:20 to 17:40: five alerts in `fast.log`, spaced about five minutes apart.
- 2026-12-07, evening: counted 530 alerts of this type. This week's `fast.log` was 154 KB.
- 2026-12-08: NetAlertX settings checked, with suppression added and Suricata restarted. Checked the count again after two intervals and there was no increase.

## Evidence
Alert lines from `fast.log`:

    12/07/2026-17:20:39.780986  [**] [1:2023472:7] ET INFO External IP Lookup Domain (myip .opendns .com in DNS lookup) [**] [Classification: Device Retrieving External IP Address Detected] [Priority: 2] {UDP} 192.168.10.98:47932 -> 208.67.222.222:53
    12/07/2026-17:25:54.534343  ... {UDP} 192.168.10.98:56487 -> 208.67.222.222:53
    12/07/2026-17:31:09.377017  ... {UDP} 192.168.10.98:37061 -> 208.67.222.222:53

Alert types in `fast.log`: 530 of `ET INFO External IP Lookup Domain`; the next highest had 43.

NetAlertX setting: `netalertx-internet-ip-setting-2026-12-08.png`. Plugin `INTRNT`, schedule `*/5 * * * *`, argument `-4 myip.opendns.com @resolver1.opendns.com`.

## Source and destination
- Source: docker-host, 192.168.10.98, VLAN 10, random high UDP port.
- Destination: 208.67.222.222 (OpenDNS resolver), UDP 53.
- Seen on the mirror port as the traffic leaves through the router.

## Classification
Benign policy event, the signature did what it is meant to do (spotting an external IP lookup) and the lookup was expected.

## Impact
- No harm done. OpenDNS already sees the network's public address, because the query comes from it.
- The lookup goes straight to OpenDNS instead of through Pi-hole, so it is not filtered or logged there.
- About 290 alerts a day from one source would hide real alerts.

## Response
- Confirmed the source in NetAlertX (setting above).
- Enabled `threshold-file` in `suricata.yaml` (it was commented out) and added this to `threshold.config`:

      suppress gen_id 1, sig_id 2023472, track by_src, ip 192.168.10.98

- Restarted Suricata. The count of alerts of this type stayed the same after two five-minute intervals.

## Tuning or prevention
- The suppression covers one signature for one host, a different host doing the same lookup would still alert.
- This lookup cannot go through Pi-hole: Pi-hole forwards to Cloudflare, which cannot answer `myip.opendns.com`.
- Any rule I write for DNS that does not go to Pi-hole would fire up on this lookup, so it needs an exclusion for 192.168.10.98.
- If NetAlertX moves to another host, or its address changes, the suppression will need updating.
- 2026-12-10: my own rule 1000003 (DNS not sent to Pi-hole) also fires on this lookup every five minutes. I suppressed it by destination for the two OpenDNS resolvers (208.67.222.222 and 208.67.220.220) in `threshold.config`. Other DNS from docker-host to outside resolvers still alerts. The trade-off is anything else that sends DNS to those two addresses is hidden too.

      suppress gen_id 1, sig_id 1000003, track by_dst, ip 208.67.222.222
      suppress gen_id 1, sig_id 1000003, track by_dst, ip 208.67.220.220

(Change made 2026-12-10 on the Suricata VM; `suricata -T` passed, then reload. The old file is `threshold.config.bak-2026-12-10`.)
