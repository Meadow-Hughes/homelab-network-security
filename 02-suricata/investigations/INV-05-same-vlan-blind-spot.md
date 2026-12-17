# INV-05: Same-VLAN traffic is invisible to Suricata

## Detected
2026-12-12. Not found by monitoring, deliberately caught and tested as the planned follow up to INV-04.

## Summary
I ran the same vsftpd 2.3.4 backdoor exploit used in INV-04 against Metasploitable 2 (192.168.30.50), but this time  from `lab-test` (192.168.30.11) instead of my laptop. Both hosts are on VLAN 20. The exploit worked identically, I got full root access confirmed by`id` and `whoami`. Suricata logged nothing at all for this traffic, and the router also saw nothing. The same exact traffic, from the Admin network instead, reliably fires a Suricata alert every time. This confirms that there is a blind spot where Suricata and the router only see traffic that actually crosses the router. Traffic between the two hosts on the same VLAN (and two VMs on the same Proxmox bridge) stays invisible and undetected.

## Timeline
- 2026-12-11: Ran vsftpd backdoor from my laptop (Admin network) against Metasploitable 2. Confirmed in `fast.log` each time by it's built-in signature `GPL ATTACK_RESPONSE id check returned root` (sid 2100498), See INV-04.
- 2026-12-12: Rolled back Metasploitable 2 to a `clean` snapshot and rebooted. The same IP address as before was handed out (192.168.30.50).
- 2026-12-12, from `lab-test` (192.168.30.11): I ran the same identical trigger-and-read sequence used in INV-04, this time staying entirely within VLAN 20.
- Checked `fast.log` on the Suricata VM for both 192.168.30.11 and the attack window. Nothing related showed up, except for the unrelated DNS-bypassing background noise.
- Checked the router's `vuln: metasploitable2 no outbound` rule counter. That rule only matches Metasploitable's outbound connections, not inbound traffic arriving. The count is Metasploitable's own DNS queries since boot; unrelated to the test.

## Evidence
Output from `lab-test` (same commands as INV-04, but instead only run locally within VLAN 20):

    220 (vsFTPd 2.3.4)
    331 Please specify the password.
    500 OOPS: priv_sock_get_result
    Connection to 192.168.30.50 6200 port [tcp/*] succeeded!
    uid=0(root) gid=0(root)
    root

Suricata, `fast.log` filtered for 192.168.30.11,around and after the test window: no hits on ports 21 or 6200 and no `ATTACK_RESPONSE` alerts of any kind. The only lines present are the DNS-bypass alerts (rule 1000003), unrelated to this test and present before.

Router rule stats `vuln: metasploitable2 no outbound`: 2,359 packets / 232,729 bytes recorded at the time of the test, which is consistent with Metasploitable's typical ~10 second DNS retries after reboot; nothing related to the test itself. No router rule exists for traffic between two Lab addresses because that traffic never hits the forward chain.

## Source and destination
- Source (attacker): `lab-test`, 192.168.30.11, VLAN 20
- Target: Metasploitable 2, 192.168.30.50, VLAN 20 
- Source and target live in the same subnet, same Proxmox host, and same virtual bridge.

## Classification
Confirmed architectural blind spot and not a broken rule. 

## Why this happens
Suricata only sees what the switch mirrors. The mirror is set on the uplink from Proxmox to the switch (port 1, mirrored to port 4). Traffic between `lab-test` and Metasploitable 2 never leaves the Proxmox host. Both VMs are tagged into the same VLAN on the same Linux bridge (`vmbr0`). The hypervisor switches that traffic inside its own software bridge. That traffic may never actually reach the physical NIC towards the switch, even a mirror port configured to cover all of the VLAN's traffic would not help, as the traffic still never reaches the switch. 

The router sees even less traffic between two addresses in the same /24 as it is never routed, so the traffic never reaches the forward chain.

## Impact
Any compromise that spreads laterally between VMs on the same VLAN, would be completely invisible to this setup and would go undetected. The custom rules and the built-in ruleset only ever see what crosses the router, which excludes same-subnet traffic.

## Response
None. This is a known limitation of a single mirrored-port setup.

## Tuning or prevention
Options, have not yet done:
- **Per-VM firewall rules in Proxmox** Turn on Proxmox's per-VM firewall (`Datacenter > VM > Firewall`). This filters at the hypervisor level, before the traffic enters the virtual switch path.
- **Splitting lab hosts across separate VLANs or separate physical hosts** This would force traffic through the router or the switch, where it could be seen. But this works against the point of having a shared Lab VLAN.
- **A second mirror port, or a software tap inside Proxmox itself** Adding a second mirror, or run Suricata as a VM directly on vmbr0 instead of off a physical mirror port. That would see the traffic, but it adds more complexity, and I not interested in that as of right now.
- For now i'm leaving it documented and unfixed. The Lab VLAN is deliberately set up so I can run vulnerable machines machines against eachother. I know exactly where the blind spot is (which I think is most useful and important) so i'm leaving it as is.
