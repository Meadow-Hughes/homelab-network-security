# TCP retransmissions

**Captured:** `timeout 60 tcpdump -i enx00e06c7a2d2d -nn tcp port 80 -w 05-tcp-retransmission.pcap` on the Suricata VM's mirror interface.

**Generated with:** I added artificial packet loss on `lab-test`'s interface, with the command (`tc qdisc add dev eth0 root netem loss 10%`). I then ran `wget --timeout=15 --tries=3 -O /dev/null http://info.cern.ch/` to generate some traffic that would need to actually retransmit. Real retransmissions don't often show up on a healthy network, so I introduced 10% packet loss in order to view retransmissions.

**Filter:** `tcp.analysis.retransmission`, then filtered by `tcp.port==80` to see it in context.

![Retransmission, filtered](05-tcp-retransmission-expanded.png)
![Retransmission in context](05-tcp-retransmission-full-list.png)

The first screenshot isolates the packet(s) Wireshark flagged as retransmissions. The second shows the same traffic unfiltered, with the retransmitted packet sitting next to the original it duplicates with the same sequence number, sent again after the sender didn't see an ACK in time.

This confirms TCP's retry behaviour works as expected under loss: a dropped packet gets resent rather than the connection failing silently. Note: the first few attempts against a different target in the Services zone timed out completely instead of retransmitting, which turned out to be the firewall correctly blocking Lab -> Services traffic. Moving the test to an internet target resolved this.
