# DHCP

**Captured:** `tcpdump -i enx00e06c7a2d2d -nn port 67 or port 68 -c 50 -w 02-dhcp.pcap` on the Suricata VM's mirror interface.

**Generated with:** to generate the traffic I flushed the existing address on `lab-test` with `ip addr flush dev eth0` and then ran `udhcpc -i eth0`. I used udhcpc here instead of dhclient as `lab-test` is an Alpine Linux VM.

**Filter:** `dhcp`

![DHCP exchange and ACK](02-dhcp-ack.png)

This screenshot shows the full four-message exchange (DISCOVER -> OFFER -> REQUEST -> ACK sequence) for transaction `0x3132401d`. The client is `lab-test` (192.168.30.11) talking to the DHCP server at `192.168.30.1`. The ACK packet is expanded, showing the assigned IP, subnet mask, router, DNS server, lease time, and server identifier.

This confirms `lab-test` gets a proper lease from the Lab VLAN's own DHCP server rather than picking up an address from somewhere else.
