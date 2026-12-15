# DNS

**Captured:** `tcpdump -i enx00e06c7a2d2d -nn port 53 -c 100 -w 01-dns.pcap` on the Suricata VM's mirror interface.

**Generated with:** this is normal browser and background traffic from the Admin laptop (192.168.88.244) querying `sync-v2.brave.com` via Pi-hole (192.168.10.100).

**Filter:** `dns`

![DNS query](01-dns-query.png)
![DNS response](01-dns-response.png)

First screenshot is the query packet (transaction ID `0x1f9a`, asking for the AAAA record for `sync-v2.brave.com`). The second screenshot is the matching response, with the Answers section expanded showing the CNAME pointing to `sync-alb-152764135.us-west-2.elb.amazonaws.com` and the six resolved A records.

This proves DNS from Admin resolves correctly through Pi-hole rather than bypassing it, and shows what a full query/response pair looks like at the packet level (matching transaction IDs, question and answer sections, TTLs, etc).
