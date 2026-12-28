## Module 02 — ARP Investigation

### Linux Commands

- `ip neigh` — Displays the IPv4 and IPv6 neighbour cache, including IP-to-MAC address mappings.
- `wireshark &` — Launches Wireshark as a background process.
- `sudo ip neigh del 192.168.0.1 dev eth0` — Deletes the default gateway's cached neighbour entry from the Ethernet interface.
- `ping -c 4 192.168.0.1` — Sends four ICMP Echo Requests to the default gateway, triggering ARP resolution if required.
- `xfce4-screenshooter -r` — Captures a selected region of the screen for evidence collection.

### Wireshark Display Filters

- `arp` — Displays all ARP packets.
- `arp.opcode == 1` — Displays ARP requests.
- `arp.opcode == 2` — Displays ARP replies.
- `arp.src.proto_ipv4 == 192.168.0.14` — Displays ARP packets originating from the Kali IP address.
- `arp.dst.proto_ipv4 == 192.168.0.1` — Displays ARP packets targeting the default gateway's IP address.
- `eth.dst == ff:ff:ff:ff:ff:ff` — Displays Ethernet broadcast frames.

The primary filter used in this investigation was `arp`. The remaining filters can be used for further targeted analysis.

## ICMP Investigation

### Linux Commands

- `ping -c 4 192.168.0.1` — Sends four ICMP Echo Requests to the default gateway to test internal network connectivity.
- `ping -c 4 8.8.8.8` — Sends four ICMP Echo Requests to an external IP address to test internet connectivity.
- `sudo ip neigh del 192.168.0.1 dev eth0` — Removes the cached gateway mapping, allowing fresh ARP resolution when required.
- `capinfos captures/icmp-internal.pcapng` — Displays metadata and integrity hashes for the internal ICMP capture.
- `capinfos captures/icmp-external.pcapng` — Displays metadata and integrity hashes for the external ICMP capture.

### Wireshark Display Filters

- `icmp` — Displays all IPv4 ICMP packets.
- `arp || icmp` — Displays ARP or ICMP packets.
- `icmp && ip.addr == 8.8.8.8` — Displays ICMP packets involving the external destination.
- `icmp && ip.addr == 192.168.0.1` — Displays ICMP packets involving the default gateway.

### Additional Filters for Reference

- `icmp.type == 8` — Displays ICMP Echo Requests.
- `icmp.type == 0` — Displays ICMP Echo Replies.
- `icmp.type == 3` — Displays ICMP Destination Unreachable messages.
- `icmp.type == 11` — Displays ICMP Time Exceeded messages.
