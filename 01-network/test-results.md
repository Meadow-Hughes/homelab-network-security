# Firewall test results

Proving each decision rule in `firewall-policy.md` actually holds. Detection tests are in `02-suricata/test-cases.md` - this file is about whether traffic is actually allowed or blocked, as per the rules written.

| # | From | Test | Expected | Actual | Evidence |
|---|---|---|---|---|---|
| 1 | Lab (`lab-test`) | `nslookup example.com` (via Pi-hole) | Works | Passed | `02-suricata/test-cases.md` TC-04 |
| 2 | Lab (`lab-test`) | ping to docker-host (192.168.10.98) | Blocked | Passed - 100% packet loss | TC-02 |
| 3 | Lab (`lab-test`) | SSH to docker-host | Blocked, but attempt was visible to Suricata | Passed | TC-05 |
| 4 | Lab (`lab-test`) | port scan of itself from Admin | Detected (sid 1000002) | Passed | TC-03 |
| 5 | Admin (laptop) | reach Lab (`lab-test`, Metasploitable 2) | Allowed | Passed - SSH login and exploitation worked throughout | TC-06, INV-04 |
| 6 | Admin (laptop) | reach Services (Proxmox web UI, SSH to docker-host/Suricata) | Allowed, specific ports | Passed - used throughout this project | ongoing use |
| 7 | Metasploitable 2 (192.168.30.50) | ping 8.8.8.8, DNS to 1.1.1.1 and Pi-hole, SSH-similar connect to docker-host | All blocked | Passed - 100% packet loss, DNS timed out, router drop counter increased | TC-06 |
| 8 | Lab (`lab-test`) attacking Metasploitable 2 | same exploit Suricata reliably catches from Admin | Firewall irrelevant here (in the same subnet); Suricata expected to be blind | Passed (confirmed blind) | TC-07, INV-05 |
| 9 | Outside (mobile data) | reach router's public IP address, ports 22, 80, 443, 3000, 8006, 8291, 20211 (tested via canyouseeme.org) | Closed | Passed - all 7 ports closed/timed out | consistent with no `dstnat` rules existing |
| 10 | Other (iPhone, guest Wi-Fi) | reach Admin (`python3 -m http.server 8000` on the laptop) | Blocked | Passed - no directory listing loaded | `seg: other to private ranges` counter: 24 packets / 1536 bytes dropped during the test |
| 11 | Other (guest Wi-Fi) | reach Services, Lab | Blocked | Not individually tested from Other specifically, but is covered by the same "other to private ranges" rule verified during segmentation stage | `router/segmentation-tests-2026-12-04.txt` |
| 12 | Admin (laptop) | ping to Other (iPhone's live lease, 192.168.40.10) | Allowed | Passed - 0% loss | - |
