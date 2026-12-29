# Network Traffic Analysis & Threat Detection Using Wireshark

## Project Overview

A hands-on cybersecurity project focused on network traffic analysis, protocol investigation, network troubleshooting and security threat detection using Wireshark.

The project follows a structured investigative approach, beginning with fundamental networking protocols and progressing towards advanced packet analysis, suspicious traffic identification and defensive security investigations.

All practical investigations are supported by packet captures, screenshots, command references, observations and technical documentation.

## Project Objectives

- Understand real-world network communication.
- Capture and analyse network packets using Wireshark.
- Investigate network and transport-layer protocols.
- Establish baselines for normal network behaviour.
- Identify network anomalies and potential security threats.
- Develop practical network troubleshooting skills.
- Preserve and verify packet capture evidence.
- Produce structured cybersecurity investigation reports.

## Lab Environment

| Component | Specification |
|---|---|
| Operating System | Kali Linux |
| Environment | Physical Machine |
| Processor | Intel Core i3-550 @ 3.20 GHz |
| RAM | 8 GB |
| Architecture | x86_64 |
| Network Interface | eth0 |
| Connection Type | Ethernet |
| Kernel | Linux 6.19.14+kali-amd64 |

### Tools and Technologies

| Tool | Purpose |
|---|---|
| Wireshark 4.6.6 | Graphical packet capture and analysis |
| TShark | Command-line packet analysis |
| Dumpcap | Network packet capturing |
| Capinfos | Packet capture metadata verification |
| cURL 8.20.0 | Controlled network traffic generation |
| Nmap 7.99 | Planned authorised network security investigations |
| Linux Networking Utilities | Network configuration and troubleshooting |
| Git 2.53.0 | Version control |
| GitHub | Project documentation and portfolio |

## Project Roadmap

### Module 01 — Lab Setup

- [x] Physical lab environment configuration
- [x] Software and tool verification
- [x] Network interface identification
- [x] IP addressing and routing analysis
- [x] Network configuration documentation

### Module 02 — Network Discovery

- [x] ARP request analysis
- [x] ARP reply analysis
- [x] Gratuitous ARP analysis
- [x] Broadcast and unicast communication
- [x] Internal ICMP connectivity
- [x] External ICMP connectivity
- [x] TTL and RTT analysis
- [x] Internal vs external communication comparison
- [x] Evidence verification and documentation

### Module 03 — Protocol Analysis

- [x] TCP — Transmission Control Protocol
- [X] UDP — User Datagram Protocol
- [ ] DNS — Domain Name System
- [ ] DHCP — Dynamic Host Configuration Protocol
- [ ] HTTP — Hypertext Transfer Protocol
- [ ] HTTPS/TLS — Encrypted Communication

### Module 04 — Advanced Wireshark Analysis

- [ ] Advanced capture and display filters
- [ ] TCP and UDP stream analysis
- [ ] Protocol hierarchy
- [ ] Endpoints and conversations
- [ ] I/O graphs
- [ ] Expert Information
- [ ] Network performance analysis

### Module 05 — Threat Detection

- [ ] TCP port scanning detection
- [ ] ARP spoofing identification
- [ ] Suspicious DNS traffic analysis
- [ ] ICMP anomaly investigation
- [ ] Malware PCAP investigation

### Module 06 — Final Report

- [ ] Consolidated investigation findings
- [ ] Security assessment
- [ ] Evidence review
- [ ] Final technical investigation report

## Investigation Index

| Module | Investigation | Status | Documentation |
|---|---|---|---|
| 01 | Lab Setup | Completed | [View Investigation](01-lab-setup/README.md) |
| 02 | ARP and ICMP | Completed | [View Investigation](02-network-discovery/README.md) |
| 03.1 | TCP | Completed | [View Investigation](03-protocol-analysis/tcp/README.md) |
| 03.2 | UDP | Completed | [View Investigation](03-protocol-analysis/udp/README.md) |
| 03.3 | DNS | Pending | — |
| 03.4 | DHCP | Pending | — |
| 03.5 | HTTP | Pending | — |
| 03.6 | HTTPS/TLS | Pending | — |
| 04 | Advanced Analysis | Pending | — |
| 05 | Threat Detection | Pending | — |
| 06 | Final Report | Pending | — |

## Key Investigation Findings

### 1. ARP Analysis

Successfully captured and analysed:

- Broadcast ARP requests.
- Unicast ARP replies.
- Gratuitous ARP announcements.
- IPv4-to-MAC address resolution.
- Ethernet addressing and frame structure.

The investigation established a baseline for normal ARP behaviour and introduced the security implications of ARP spoofing and cache poisoning.

### 2. ICMP Analysis

Internal and external connectivity experiments were performed using ICMP Echo Requests and Echo Replies.

| Metric | Internal | External |
|---|---:|---:|
| Echo Requests | 4 | 4 |
| Echo Replies | 4 | 4 |
| Observed Packet Loss | 0% | 0% |
| Request TTL | 64 | 64 |
| Reply TTL | 30 | 119 |
| Average RTT | 1.590 ms | 36.065 ms |

The investigation demonstrated differences between local and external network communication, routing behaviour and network latency.

### 3. TCP Analysis

A complete TCP connection lifecycle was captured and investigated.

The investigation covered:

- TCP three-way handshake.
- TCP header fields and control flags.
- Raw and relative sequence numbers.
- Maximum Segment Size (MSS).
- Window scaling.
- Reliable data transmission.
- Cumulative acknowledgements.
- Flow control and congestion control concepts.
- Graceful connection termination.
- Duplicate acknowledgements.
- Retransmissions.
- Out-of-order packets.

### TCP Investigation Statistics

| Metric | Observed Value |
|---|---:|
| Controlled Connection Packets | 27 |
| TCP Diagnostic Packets | 16 |
| Connection Capture Duration | 408.304 ms |
| Client-to-Server TCP Payload | 1891 bytes |
| Server-to-Client TCP Payload | 7731 bytes |
| Total TCP Payload | 9622 bytes |

TCP diagnostic events were examined as potential indicators of network performance issues rather than automatically classified as security incidents.

## Packet Analysis Evidence

### Network Configuration

![Network Configuration](01-lab-setup/screenshots/network-configuration.png)

### ARP Request

![ARP Request](02-network-discovery/screenshots/arp-request.png)

### ARP Reply

![ARP Reply](02-network-discovery/screenshots/arp-reply.png)

### Gratuitous ARP

![Gratuitous ARP](02-network-discovery/screenshots/gratuitous-arp.png)

### Internal ICMP Communication

![Internal ICMP](02-network-discovery/screenshots/icmp-internal-overview.png)

### External ICMP Communication

![External ICMP](02-network-discovery/screenshots/icmp-external-overview.png)

### TCP Three-Way Handshake

![TCP Three-Way Handshake](03-protocol-analysis/tcp/screenshots/tcp-handshake.png)

## Investigation Methodology

Each investigation follows a structured workflow:

1. Define the investigation objective.
2. Generate controlled network traffic.
3. Capture packets using Wireshark.
4. Apply appropriate display filters.
5. Inspect protocol headers and packet fields.
6. Identify communication patterns and anomalies.
7. Extract structured information using TShark.
8. Export relevant packet capture evidence.
9. Verify metadata and record integrity hashes.
10. Document observations and security implications.

## Repository Structure

```text
wireshark-network-investigation/
│
├── README.md
├── COMMANDS.md
├── .gitignore
│
├── 01-lab-setup/
│   ├── README.md
│   └── screenshots/
│
├── 02-network-discovery/
│   ├── README.md
│   ├── COMMANDS.md
│   ├── captures/
│   └── screenshots/
│
├── 03-protocol-analysis/
│   ├── tcp/
│   │   ├── README.md
│   │   ├── COMMANDS.md
│   │   ├── captures/
│   │   └── screenshots/
│   ├── udp/
│   ├── dns/
│   ├── dhcp/
│   ├── http/
│   └── https/
│
├── 04-advanced-analysis/
│
├── 05-threat-detection/
│   ├── port-scanning/
│   ├── arp-spoofing/
│   ├── suspicious-dns/
│   ├── icmp-anomalies/
│   └── malware-pcap/
│
└── 06-final-report/
```

This structure represents the local project and its planned expansion. Raw captures and empty directories may not appear in the GitHub repository.

## Command References

- [General Linux Commands and Wireshark Filters](COMMANDS.md)
- [Network Discovery Command Reference](02-network-discovery/COMMANDS.md)
- [TCP Command Reference](03-protocol-analysis/tcp/COMMANDS.md)

## Evidence Integrity and Privacy

Packet capture files are verified using Capinfos and SHA-256 fingerprints.

Evidence verification includes:

- Packet count
- File format
- Capture duration
- Timestamp precision
- Network encapsulation
- Capture interface
- Cryptographic integrity hashes

Raw PCAP and PCAPNG files are maintained locally and excluded from public version control through `.gitignore` to protect potentially sensitive network information.

Screenshots and written documentation provide supporting evidence for the published investigations.

## Skills Developed

### Networking

- TCP/IP networking fundamentals
- Ethernet frame analysis
- IP addressing and routing
- ARP and ICMP analysis
- TCP connection management
- Network performance analysis

### Cybersecurity

- Defensive network traffic analysis
- Network security monitoring fundamentals
- Protocol inspection
- Network anomaly identification
- Packet capture investigation
- Evidence integrity verification

### Technical Tools

- Wireshark
- TShark
- Capinfos
- Linux networking utilities
- cURL
- Git and GitHub

### Documentation

- Structured investigation reports
- Technical command references
- Evidence collection
- Security findings documentation

## Ethical and Legal Disclaimer

This project is conducted for educational purposes and defensive cybersecurity learning.

All active investigations are restricted to authorised systems and controlled environments.

Potentially disruptive security experiments will be performed in isolated lab environments.

The project does not promote unauthorised network access, interception or malicious activities.

## Project Status

**Status:** In Progress

**Completed:** Lab Setup, Network Discovery and TCP Analysis.

**Current Phase:** Module 03 — Protocol Analysis.

**Next Investigation:** UDP — User Datagram Protocol.

---

## Author

**Romit Chaudhuri**

B.Tech Computer Science and Engineering — Artificial Intelligence & Machine Learning

Cybersecurity | Network Security | Defensive Security | SOC Analysis

[GitHub Profile](https://github.com/Romit-RC7)

---

*This repository is continuously updated as new network investigations and cybersecurity practicals are completed.*
## Protocol Investigations

- [TCP Analysis](03-protocol-analysis/tcp/README.md)

## Command Reference

[Linux Commands and Wireshark Filters](COMMANDS.md)
### Capture Overview

![ARP Capture Overview](screenshots/arp-overview.png)
- [UDP Command Reference](03-protocol-analysis/udp/COMMANDS.md)

