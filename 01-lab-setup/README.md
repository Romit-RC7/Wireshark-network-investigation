# Module 01 — Lab Setup and Network Configuration

## Objective

Establish and verify a physical network analysis environment for packet capturing, protocol investigation and network security analysis using Wireshark.

## Software Environment

| Tool | Version |
|---|---|
| Wireshark | 4.6.6 |
| Git | 2.53.0 |
| Nmap | 7.99 |
| cURL | 8.20.0 |

## Network Configuration

| Parameter | Value |
|---|---|
| Network Interface | eth0 |
| Connection Type | Ethernet |
| IPv4 Address | 192.168.0.14 |
| Subnet Mask | 255.255.255.0 |
| Network Address | 192.168.0.0/24 |
| Default Gateway | 192.168.0.1 |
| Connection Status | Connected |

## Commands Executed

- `ip -br a` — Identify network interfaces and IP addresses.
- `ip route` — Examine routing information.
- `ip neigh` — Examine IPv4 and IPv6 neighbour entries.
- `nmcli device status` — Verify network connectivity.
- `dumpcap -D` — Enumerate available packet capture interfaces.

## Observations

- The Ethernet interface was active and connected.
- The routing table contained a DHCP-associated default route.
- The IPv4 gateway neighbour entry was in the REACHABLE state.
- IPv6 neighbour entries were also present.
- The eth0 interface was successfully enumerated by dumpcap.

## Evidence

![Network Configuration](screenshots/network-configuration.png)

## Security Considerations

- Investigations are restricted to authorised network traffic.
- Raw packet captures are excluded from version control by default.
- Sensitive network identifiers are reviewed before publication.
- Potentially disruptive security experiments will be conducted in an isolated environment.

## Conclusion

The physical Kali Linux environment has been successfully configured and verified for network traffic analysis. 
Interface enumeration and network connectivity checks have been completed. The next module will establish normal ARP and ICMP traffic behaviour.
