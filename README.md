# networking-notes

# How a TCP Connection Crosses Networks
Computer 1 (`10.1.1.100`) opens a web page on Computer 2 (`172.16.1.100`, port 80) across three networks joined by two routers.

## Steps

1. **Find the route:** Computer 2 is on a different network, so Computer 1 sends traffic to its gateway, Router A (`10.1.1.1`), 
 using ARP to find its MAC address if needed.
2. **TCP segment:** Source port 50000, destination port 80, with the SYN flag set to start a connection.
3. **IP datagram:** Adds source and destination IP addresses and a TTL of 64,then travels inside an Ethernet frame.
4. **Routing:** Router A forwards to Router B, which delivers to Computer 2. TTL drops by 1 at each router (64 -> 63 -> 62).
5. **Handshake:** SYN -> SYN-ACK -> ACK, then the browser requests the page.

## Key Point

MAC addresses change at the very hop, but IP addresses stay the same (no NAT).

## Diagrams
![Network overview](1-overview.png)
![TCP segment](2-tcp.png)
![IP datagram](3-ip.png)
