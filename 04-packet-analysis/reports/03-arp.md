# ARP

**Captured:** `tcpdump -i enx00e06c7a2d2d -nn arp -c 50 -w 03-arp.pcap` on the Suricata VM's mirror interface.

**Generated with:** I cleared the ARP cache on `lab-test` with `ip neigh flush all`, then ran `ping -c 3 192.168.30.1` to force a fresh resolution before the ping could go out.

**Filter:** `arp`

![ARP request and reply](03-arp.png)

The screenshot shows the request ("Who has 192.168.30.1? Tell 192.168.30.11") and the matching reply ("192.168.30.1 is at ..."), with the sender and target MAC/IP fields visible.

This confirms that address resolution on the Lab VLAN works as expected before any IP-layer traffic and shows what the resolution looks like.
