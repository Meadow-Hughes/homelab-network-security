# Test cases

## TC-01: Lab VM traffic reaches Suricata and a custom rule fires

Date: 2026-12-08

Purpose: check that traffic from the Lab VLAN (VLAN 20) is captured on the mirror port (Suricata) and that a rule I wrote can alert on it.

Setup:
- Lab VM `lab-test` (192.168.30.11) on VLAN 20
- Rule `rules/local.rules` (sid 9000001) matching `lab-test-marker` in an HTTP URL
- Rule file on the Suricata VM: `/var/lib/suricata/rules/local.rules`, listed under `rule-files` in `suricata.yaml` (a copy in `/etc/suricata/rules/` is not merged by `suricata-update`)

Steps (inside the Lab VM):

    wget -q http://example.com/lab-test-marker

Expected: an alert in `fast.log` with the Lab VM being the source.

Result: passed. Alert at 11:41:03 on 2026-12-08:

    [1:9000001:1] LAB test marker in request [**] [Classification: (null)] [Priority: 3] {TCP} 192.168.30.11:48334 -> 172.66.147.243:80

Notes:
- The same capture also showed Lab VM traffic earlier (Alpine mirror probes, alerts with 192.168.30.11 as source and destination).
- `testmynids.org` could not be used as a test source, because it now serves a "domain for sale" page and no longer sends the fake `uid=0(root)` response for testing rules.

## TC-02: ICMP between zones

Date: 2026-12-09

Purpose: check that rule 1000001 alerts on a ping that crosses between internal networks.

Setup:
- Rule sid 1000001 in `rules/local.rules`: ICMP echo request from `$HOME_NET` to `$HOME_NET`
- Source: Lab VM `lab-test` (192.168.30.11, VLAN 20) Target: docker-host (192.168.10.98, VLAN 10)

Steps:

    ssh meadow@192.168.30.11 'ping -c 3 192.168.10.98'

Expected: three alerts with the Lab VM as the source.

Result: passed. Three alerts, 17:44:31 to 17:44:33:

    [1:1000001:1] LOCAL ICMP echo request between internal networks [**] [Classification: Misc activity] [Priority: 3] {ICMP} 192.168.30.11:8 -> 192.168.10.98:0

Notes:
- The ping recieved no replies (100% packet loss). The router drops Lab to Services traffic, and Suricata still sees that request on the mirror port before the router drops it.
- The rule also fired at 17:02:53 for the router pinging the Lab VM (192.168.30.1 to 192.168.30.11). It will alert on any internal ping, including the router's own.

## TC-03: SYN scan

Date: 2026-12-09

Purpose: check that rule 1000002 alerts on a port scan, and does not alert on normal use.

Setup:
- Rule sid 1000002: TCP SYN, threshold `count 25, seconds 10`, tracked by source address (rev 1)
- Scan from laptop (192.168.88.244) to the Lab VM

Steps:

    sudo nmap -sS -p 1-1000 192.168.30.11

Expected: one alert for the scan.

Result, run 1 (rev 1): passed with a problem. Alert at 18:01:29:

    [1:1000002:1] LOCAL Possible TCP SYN scan [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.88.244:43494 -> 192.168.30.11:240

Nmap finished in 0.81s: 999 closed ports with port 22/tcp open.

The problem: the same rule had already alerted at 17:02:50 and 17:04:25 from the laptop to Proxmox port 8006. No scan was running at the time, and I was using the Proxmox web page. The rule counts SYN packets from one source, rather than different ports, so a browser opening many connections reaches 25 alerts in under ten seconds.

Change: raised the threshold to `count 100, seconds 10` (rev 2). The old file is kept as `local.rules.bak-2026-12-09` on the Suricata VM.

Result, run 2 (rev 2): passed. Same scan at 18:19. Alert at 18:19:36 as `[1:1000002:2]`, nmap finished in 1.02 s.

Browsing the Proxmox web page after the change: not recorded yet.

Notes:
- A scan slower than 100 connection attempts in ten seconds will not alert. Suricata's plain threshold cannot count distinct ports.
- On the laptop, `sudo` was locked for a while after failed password attempts I had done and nmap had to be installed. Neither of these affects the result.

## TC-04: DNS that skips Pi-hole

Date: 2026-12-09

Purpose: check that rule 1000003 alerts on a DNS query sent to resolver other than Pi-hole.

Setup:
- Rule sid 1000003: UDP port 53 from `$HOME_NET` (except for Pi-hole, 192.168.10.100) to anywhere except Pi-hole

Steps:

    ssh meadow@192.168.30.11 'nslookup example.com 1.1.1.1'

Expected: an alert with the Lab VM as the source.

Result: passed. Alert at 17:46:52 (two packets, one A and one AAAA query both from the same port):

    [1:1000003:1] LOCAL DNS query not sent to Pi-hole [**] [Classification: Potential Corporate Privacy Violation] [Priority: 1] {UDP} 192.168.30.11:44503 -> 1.1.1.1:53

Notes:
- The query was answered, which means the Lab VLAN can reach outside resolvers directly - the router does not force Lab DNS through Pi-hole.
- Rule 1000003 is quite general, so it also alerts for docker-host and for Proxmox (See INV-01, INV-02 and INV-03).

## TC-05: Lab host connecting to SSH on the Services VLAN

Date: 2026-12-09

Purpose: check that rule 1000004 alerts when the Lab VLAN tries to reach port 22 on VLAN 10, even though the router blocks it.

Setup:
- Rule sid 1000004: TCP SYN from 192.168.30.0/24 to 192.168.10.0/24 port 22

Steps:

    ssh meadow@192.168.30.11 'wget -q -T 3 -O /dev/null http://192.168.10.98:22; true'

Expected: an alert and a failed connection.

Result: passed. `wget` timed out. Three alerts, 17:47:04 to 17:47:06, all from the same source port:

    [1:1000004:1] LOCAL Lab host attempted SSH to Trusted VLAN [**] [Classification: Potential Corporate Privacy Violation] [Priority: 1] {TCP} 192.168.30.11:33764 -> 192.168.10.98:22

Notes:
- The three alerts are the same SYN being retransmitted after the router dropped it (about one second apart). It is actually only one connection attempt.
- `suricata -T` prints a warning for this rule: "SYN-only to port(s) 22:22 w/o direction specified, disabling for toclient direction". It is harmless, but adding `flow:to_server;` to the rule would silence it. I have not done that yet.

## TC-07: Same-VLAN attacker traffic does not reach Suricata (blind-spot test)

Date: 2026-12-12

Purpose: Check whether an attack sourced from inside VLAN 20 (rather than from Admin, across the router) shows up in Suricata or on the router at all.

Setup:
- Attacker: `lab-test` (192.168.30.11, VLAN 20)
- Target: Metasploitable 2 (192.168.30.50, VLAN 20), rolled back to the `clean` snapshot first
- Same vsftpd 2.3.4 backdoor exploit as INV-04, run identically but instead from `lab-test` over SSH instead of from the laptop

Steps (run from `lab-test`):

    (printf 'USER x:)\r\n'; printf 'PASS x\r\n'; sleep 1) | nc -q1 192.168.30.50 21; sleep 1; (printf 'id\n'; printf 'whoami\n'; sleep 2) | nc -v -q2 192.168.30.50 6200

Expected: the exploit should still work (firewall rules don't touch same-subnet traffic) but Suricata should log nothing and the router should see nothing. I expected this, because neither sits in the path between the two hosts on the same VLAN and Proxmox bridge.

Result: passed (confirmed blind spot).
- Exploit succeeded: `500 OOPS: priv_sock_get_result`, then `uid=0(root) gid=0(root)` and `root` from the backdoor shell.
- Suricata `fast.log`, filtered for 192.168.30.11: nothing for this traffic. The same exploit run from the Admin network in INV-04, reliably triggers `GPL ATTACK_RESPONSE id check returned root` (sid 2100498). Here, nothing fired.
- Router's `vuln: metasploitable2 no outbound` rule counter: unaffected. That rule only matches outbound traffic leaving 192.168.30.50, not traffic arriving at it. The count is Metasploitable’s own background DNS queries.

Notes:
- See INV-05 for the full write-up of why this happens and what it means.
- Confirms that the firewall and Suricata only cover traffic that crosses the router. Same-subnet traffic, especially between two VMs on the same Proxmox bridge, is invisible to this setup.
