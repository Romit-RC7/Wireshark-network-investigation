# Wireshark Network Investigation

A hands-on cybersecurity project focused on network traffic analysis, packet inspection, protocol investigation, network troubleshooting, and defensive threat detection using Wireshark and Kali Linux.

## Project Objectives

- Understand real-world network communication.
- Capture and analyze live network traffic.
- Investigate network protocols at different OSI layers.
- Understand normal and abnormal network behavior.
- Identify TCP communication patterns and network anomalies.
- Develop practical packet analysis and network troubleshooting skills.
- Build foundational skills for SOC analysis and network security investigations.
- Document investigations with screenshots, packet captures, commands, and technical findings.

## Lab Environment

| Component | Configuration |
|---|---|
| Operating System | Kali Linux |
| Environment | Physical Desktop |
| Network Interface | eth0 |
| Connection Type | Ethernet |
| Packet Analyzer | Wireshark 4.6.6 |
| CLI Packet Analyzer | TShark |
| Packet Capture Utility | Dumpcap |
| Capture Information Utility | Capinfos |
| Network Discovery Tool | Nmap |
| Version Control | Git |
| Repository Hosting | GitHub |

## Project Progress

### Module 01 — Lab Setup
- [x] Kali Linux environment setup
- [x] Network interface identification
- [x] IP address and routing table inspection
- [x] Network neighbor inspection
- [x] Wireshark installation verification
- [x] Capture interface verification

### Module 02 — Network Discovery
- [x] ARP request analysis
- [x] ARP reply analysis
- [x] Gratuitous ARP investigation
- [x] Internal ICMP communication
- [x] External ICMP communication
- [x] TTL and response time analysis
- [x] Packet capture verification

### Module 03 — Protocol Analysis
- [x] TCP
  - [x] Three-way handshake
  - [x] Sequence and acknowledgment numbers
  - [x] Data transmission
  - [x] TCP window size
  - [x] Connection termination
  - [x] TCP analysis events
- [x] UDP
  - [x] Connectionless communication
  - [x] UDP header analysis
  - [x] UDP request and response
  - [x] TCP vs UDP comparison
- [x] DNS
  - [x] DNS queries and responses
  - [x] A records
  - [x] AAAA records
  - [x] MX records
  - [x] NS records
  - [x] Transaction ID, TTL, and response time
- [x] DHCP
  - [x] DHCP Request
  - [x] DHCP Acknowledgment
  - [x] DHCP transaction ID
  - [x] IP address assignment confirmation
  - [x] Lease time and DHCP options
  - [ ] Full DORA sequence capture
- [ ] HTTP
- [ ] HTTPS / TLS

### Module 04 — Advanced Analysis
- [ ] Wireshark statistics
- [ ] Protocol hierarchy
- [ ] Network endpoints
- [ ] Network conversations
- [ ] Follow TCP/UDP streams
- [ ] I/O graphs
- [ ] Expert information
- [ ] Network performance analysis

### Module 05 — Threat Detection
- [ ] Port scanning detection
- [ ] ARP spoofing detection
- [ ] Suspicious DNS activity
- [ ] ICMP anomalies
- [ ] Malware traffic analysis using safe sample captures
- [ ] Indicators of compromise identification

### Module 06 — Final Investigation Report
- [ ] Consolidated investigation findings
- [ ] Network behavior assessment
- [ ] Security observations
- [ ] Investigation limitations
- [ ] Final conclusions

## Investigation Index

| Module | Investigation | Status |
|---|---|---|
| 01 | [Lab Setup](01-lab-setup/README.md) | Completed |
| 02 | [Network Discovery](02-network-discovery/README.md) | Completed |
| 03.1 | [TCP Analysis](03-protocol-analysis/tcp/README.md) | Completed |
| 03.2 | [UDP Analysis](03-protocol-analysis/udp/README.md) | Completed |
| 03.3 | [DNS Analysis](03-protocol-analysis/dns/README.md) | Completed |
| 03.4 | [DHCP Analysis](03-protocol-analysis/dhcp/README.md) | Request/ACK Completed |
| 03.5 | HTTP Analysis | Pending |
| 03.6 | HTTPS/TLS Analysis | Pending |
| 04 | Advanced Analysis | Pending |
| 05 | Threat Detection | Pending |
| 06 | Final Report | Pending |

## Key Investigation Findings

| Protocol | Observations |
|---|---|
| ARP | IP-to-MAC address resolution, broadcast requests, replies, and gratuitous ARP |
| ICMP | Internal and external connectivity, echo requests and replies, TTL and latency |
| TCP | Connection establishment, reliable data transmission, acknowledgment mechanisms, termination, and analysis events |
| UDP | Connectionless datagram communication without a transport-layer handshake |
| DNS | Domain resolution, IPv4 and IPv6 records, mail servers, name servers, and response times |
| DHCP | Network configuration confirmation, broadcast requests, unicast acknowledgments, lease duration, and configuration options |

The DHCP investigation captured the Request and ACK stages. A complete Discover, Offer, Request, and ACK (DORA) exchange has not yet been captured in this project.

TCP analysis warnings were investigated as potential network or capture anomalies and are not treated as definitive evidence of malicious activity.

## Investigation Evidence

### ARP Request

![ARP Request](02-network-discovery/screenshots/arp-request.png)

### Internal ICMP Communication

![Internal ICMP](02-network-discovery/screenshots/icmp-internal-overview.png)

### TCP Three-Way Handshake

![TCP Handshake](03-protocol-analysis/tcp/screenshots/tcp-handshake.png)

### UDP Communication

![UDP Request](03-protocol-analysis/udp/screenshots/udp-request.png)

### DNS Investigation

![DNS Overview](03-protocol-analysis/dns/screenshots/dns-overview.png)

## Project Structure

```text
wireshark-network-investigation/
├── 01-lab-setup/
├── 02-network-discovery/
│   ├── captures/
│   ├── screenshots/
│   ├── COMMANDS.md
│   └── README.md
├── 03-protocol-analysis/
│   ├── tcp/
│   ├── udp/
│   ├── dns/
│   ├── dhcp/
│   ├── http/
│   └── https/
├── 04-advanced-analysis/
├── 05-threat-detection/
│   ├── arp-spoofing/
│   ├── icmp-anomalies/
│   ├── malware-pcap/
│   ├── port-scanning/
│   └── suspicious-dns/
├── 06-final-report/
├── .gitignore
├── COMMANDS.md
└── README.md
```

## Command Reference

- [Linux Commands and Wireshark Filters](COMMANDS.md)
- [Network Discovery Commands](02-network-discovery/COMMANDS.md)
- [TCP Commands](03-protocol-analysis/tcp/COMMANDS.md)
- [UDP Commands](03-protocol-analysis/udp/COMMANDS.md)
- [DNS Commands](03-protocol-analysis/dns/COMMANDS.md)
- [DHCP Commands](03-protocol-analysis/dhcp/COMMANDS.md)

## Investigation Methodology

1. Identify the network environment and capture interface.
2. Generate controlled network traffic.
3. Capture packets using Wireshark.
4. Apply protocol-specific display filters.
5. Inspect packet headers and protocol fields.
6. Analyze communication patterns and packet sequences.
7. Export relevant packets into PCAPNG files.
8. Verify capture metadata and SHA-256 hashes using Capinfos.
9. Extract packet fields using TShark.
10. Document observations, screenshots, commands, and conclusions.

## Skills Developed

- Network protocol analysis
- Packet capture and inspection
- Wireshark display filtering
- TCP/IP networking
- Linux networking commands
- Network troubleshooting
- Command-line packet analysis
- Capture integrity verification
- Technical documentation
- Network anomaly identification
- Git and GitHub version control

## Security and Privacy

All live investigations are performed on personal or authorized network environments for educational and defensive cybersecurity purposes.

Raw PCAP and PCAPNG files are excluded from this public repository using `.gitignore` because packet captures may contain sensitive network information.

Screenshots and investigation outputs should be reviewed for sensitive information before publication.

## Project Status

**In Progress**

Currently working on Module 03 — Protocol Analysis.

Next investigation: HTTP traffic analysis, followed by HTTPS/TLS analysis.

## Author

**Romit Chaudhuri**

B.Tech Computer Science and Engineering (AI & ML)

Cybersecurity Enthusiast | Network Security | SOC Analysis

GitHub: [Romit-RC7](https://github.com/Romit-RC7)
