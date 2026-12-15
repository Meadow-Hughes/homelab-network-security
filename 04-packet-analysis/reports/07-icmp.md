# ICMP

**Captured:** `tcpdump -i enx00e06c7a2d2d -nn icmp -c 50 -w 07-icmp.pcap` on the Suricata VM's mirror interface.

**Generated with:** ran `ping -c 5 192.168.30.1` from the `lab-test` VM, targeting its own gateway.

**Filter:** `icmp`

![ICMP echo request/reply pairs](07-icmp-ping.png)
![Echo request expanded](07-icmp-ping-expanded.png)

The screenshots shows the five pairs of echo requests and replies. The request packet is expanded, showing type 8 (echo request), code 0, and the identifier and sequence numbers used by Wireshark to match each reply back to its request answer.

This confirms that the `lab-vm` can successfully reac its gateway.
