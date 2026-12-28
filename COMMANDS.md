# Wireshark Project — Command Reference

A reference of Linux commands and Wireshark filters used throughout the network traffic analysis and security investigation project.

## 1. Project Setup

- `pwd` — Displays the current working directory.
- `ls` — Lists files and directories.
- `ls -la` — Lists all files, including hidden files, with detailed information.
- `cd` — Changes the current working directory.
- `mkdir -p` — Creates directories and their parent directories if required.
- `touch` — Creates an empty file if it does not exist.
- `find . -maxdepth 2 -type d` — Lists directories up to two levels deep.
- `nano filename` — Opens a file in the Nano text editor.
- `cat filename` — Displays the contents of a file.
- `rm -f filename` — Removes a file without prompting for confirmation.
- `printf '*.pcap\n*.pcapng\n' > .gitignore` — Configures Git to ignore raw packet capture files.

## 2. Tool Verification

- `wireshark --version` — Displays the installed Wireshark version.
- `git --version` — Displays the installed Git version.
- `nmap --version` — Displays the installed Nmap version.
- `curl --version` — Displays the installed cURL version and supported protocols.
- `dumpcap -D` — Lists available packet capture interfaces.

## 3. Network Configuration

- `ip a` — Displays network interfaces, IP addresses and MAC addresses.
- `ip -br a` — Displays network interfaces and IP addresses in a concise format.
- `ip route` — Displays the routing table, default gateway and network routes.
- `ip neigh` — Displays IPv4 ARP and IPv6 neighbour discovery cache entries.
- `nmcli device status` — Displays network devices and their connection status.
- `nmcli connection show --active` — Lists active network connections.
- `nmcli device show eth0` — Displays detailed configuration of the Ethernet interface.

## 4. ARP Investigation

- `wireshark &` — Launches Wireshark as a background process.
- `sudo ip neigh del 192.168.0.1 dev eth0` — Removes the default gateway's cached neighbour entry to trigger fresh address resolution.
- `ping -c 4 192.168.0.1` — Sends four ICMP Echo Requests to the default gateway.
- `ip neigh` — Verifies the neighbour mapping after ARP resolution.

## 5. Wireshark Display Filters

### ARP

- `arp` — Displays all ARP packets.
- `arp.opcode == 1` — Displays ARP requests.
- `arp.opcode == 2` — Displays ARP replies.
- `arp.src.proto_ipv4 == 192.168.0.14` — Displays ARP packets with the Kali machine's sender IP address.
- `arp.dst.proto_ipv4 == 192.168.0.1` — Displays ARP packets targeting the gateway's IP address.
- `eth.dst == ff:ff:ff:ff:ff:ff` — Displays Ethernet broadcast frames.

## 6. Evidence Collection

- `clear` — Clears the terminal display.
- `xfce4-screenshooter -r` — Captures a selected region of the screen.

---

This document will be updated as additional investigations are completed.
