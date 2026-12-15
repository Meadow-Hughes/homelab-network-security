# HTTP

**Captured:** `tcpdump -i enx00e06c7a2d2d -nn tcp port 80 -c 100 -w 08-http.pcap` on the Suricata VM's mirror interface.

**Generated with:** ran`wget -O /dev/null http://info.cern.ch/` from the `lab-test` VM.

**Filter:** `http`

![HTTP request/response](08-http.png)
![GET request expanded](08-http-expanded.png)

The screenshots show the GET request and the 200 OK response. The GET request is expanded, showing the request line and headers (Host, User-Agent) in plain text.

This confirms that HTTP is fully plain text and has no encryption at any layer, unlike the TLS handshake, in comparison, where only the SNI hostname is visible and the rest is encrypted. 
