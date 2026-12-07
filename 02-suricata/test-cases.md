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
