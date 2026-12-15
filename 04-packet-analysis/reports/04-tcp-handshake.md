# TCP handshake

**Captured:** `tcpdump -i enx00e06c7a2d2d -nn tcp port 8006 -c 100 -w 04-tcp-handshake.pcap` on the Suricata VM's mirror interface.

**Generated with:** ran `curl -Ik https://192.168.10.253:8006` from the Admin laptop against Proxmox's web UI.

**Filter:** `tcp.flags.syn==1`, then removed the filter to see the full exchange in sequence.

![SYN-ACK expanded](04-tcp-syn-ack.png)
![Three-way handshake](04-tcp-3-way-handshake.png)

The screenshots show the SYN, SYN-ACK and ACK that open the TCP connection before Proxmox returns its 501 response to the HEAD request. The SYN-ACK packet is expanded so you can see the flags and the sequence/acknowledgement numbers.

This confirms the three-way handshake completes correctly between Admin and Services before any application data is exchanged, and shows how the sequence numbers in each direction relate with eachother.
