# TLS handshake

**Captured:** `tcpdump -i enx00e06c7a2d2d -nn tcp port 443 -c 100 -w 06-tls-handshake.pcap` on the Suricata VM's mirror interface.

**Generated with:** ran `wget --no-check-certificate -O /dev/null https://example.com/` from the `lab-test` VM.

**Filter:** `tls.handshake`

![TLS handshake sequence](06-tls-handshake.png)
![ClientHello expanded](06-tls-handshake-expanded.png)

The screenshots show the different stages of the TLS handshake, showing the ClientHello, ServerHello and Certificate messages, before the encrypted application data is then exchanged. The ClientHello packet is expanded, with it showing the requested hostname (`example.com`), the TLS version offered by the client and the cipher suites it supports.

This capture shows hoe the handshake negotiates before anything is encrypted. It also shows what can still be seen by someone monitoring the network versus what disappears once the session key is established. Note: In this capture the SNI hostname is visible, despite the application data that follows being encrypted.
