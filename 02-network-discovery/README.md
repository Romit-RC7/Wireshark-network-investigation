# Module 02 — Network Discovery and ARP Analysis

## 1. Objective

To investigate how devices discover each other, resolve IPv4 addresses into MAC addresses and establish communication within a local network using the Address Resolution Protocol (ARP).

## 2. Lab Environment

| Parameter | Value |
|---|---|
| Operating System | Kali Linux |
| Environment | Physical Machine |
| Network Interface | eth0 |
| Connection Type | Ethernet |
| Host IP Address | 192.168.0.14 |
| Default Gateway | 192.168.0.1 |
| Network Address | 192.168.0.0/24 |
| Subnet Mask | 255.255.255.0 |
| Analysis Tool | Wireshark 4.6.6 |

## 3. Address Resolution Protocol (ARP)

ARP is a protocol used to resolve IPv4 addresses into MAC addresses within a local network.

IP addresses provide logical addressing at the Network Layer (Layer 3), while MAC addresses enable Ethernet frame delivery at the Data Link Layer (Layer 2).

ARP bridges these two addressing mechanisms.

### ARP Resolution Process

1. The source device determines the next-hop IP address using its routing table.
2. The device checks its neighbour cache for the corresponding MAC address.
3. If a usable mapping is unavailable, it generates an ARP request.
4. The request is broadcast within the local broadcast domain.
5. Receiving devices examine the target IP address.
6. The device owning the requested IP address normally sends a unicast ARP reply containing its MAC address.
7. The requesting device stores the resolved IP-to-MAC mapping in its neighbour cache.
8. Ethernet communication proceeds using the resolved MAC address.

## 4. Investigation Methodology

- Examined the existing neighbour cache.
- Started packet capturing on the eth0 interface.
- Applied the ARP display filter.
- Deleted the default gateway's cached neighbour entry.
- Generated ICMP traffic towards the default gateway.
- Captured and analysed the resulting ARP packets.
- Examined an additional Gratuitous ARP announcement observed during the capture.

### Commands Executed

```bash
ip neigh
wireshark &
sudo ip neigh del 192.168.0.1 dev eth0
ping -c 4 192.168.0.1
```

### Wireshark Display Filter

```text
arp
```

Detailed command explanations are available in the [Command Reference](../COMMANDS.md).

## 5. Captured Packet Overview

| Packet Number | Protocol | Packet Type | Description |
|---|---|---|---|
| 1851 | ARP | Gratuitous ARP Announcement | Announcement for 192.168.0.2 |
| 2632 | ARP | Request | Kali requests the gateway's MAC address |
| 2633 | ARP | Reply | Gateway provides its MAC address |

Three ARP packets were displayed from a total of 3448 captured packets.

## 6. Gratuitous ARP Analysis

**Packet Number:** 1851

**Packet Type:** ARP Announcement

**Announced IP Address:** 192.168.0.2

### What is Gratuitous ARP?

Gratuitous ARP (GARP) is an unsolicited ARP message sent by a device to announce its own IP-to-MAC address mapping within a local network.

Unlike normal ARP resolution, Gratuitous ARP does not require another device to initiate a request.

Gratuitous ARP can be transmitted using an ARP request or an unsolicited ARP reply.

### Packet Observation

During the investigation, an ARP Announcement associated with the IP address 192.168.0.2 was captured.

This packet was independent of the ARP request and reply exchanged between the Kali machine and its default gateway.

### Purpose of Gratuitous ARP

- Announces a device's IP-to-MAC address mapping.
- Helps update neighbouring devices' ARP caches.
- Helps identify conflicting IP addresses.
- Advertises changes in network address mappings.
- Supports network failover and high-availability configurations.

### Security Significance

Gratuitous ARP is a legitimate networking mechanism. However, fraudulent unsolicited ARP messages may be used to manipulate neighbour caches.

The presence of a Gratuitous ARP announcement alone is not sufficient evidence of malicious activity.

### Packet Evidence

![Gratuitous ARP Announcement](screenshots/gratuitous-arp.png)

## 7. ARP Request Analysis

**Packet Number:** 2632

**Captured Length:** 42 bytes

The Kali machine generated an ARP request to discover the MAC address of the default gateway.

The request contained the following information:

```text
Who has 192.168.0.1? Tell 192.168.0.14
```

### Ethernet II Header

| Field | Observed Value | Description |
|---|---|---|
| Source MAC | Kali MAC address | Identifies the sender |
| Destination MAC | ff:ff:ff:ff:ff:ff | Ethernet broadcast address |
| EtherType | 0x0806 | Identifies the ARP protocol |
| Header Size | 14 bytes | Standard Ethernet II header |

### ARP Header

| Field | Observed Value | Description |
|---|---|---|
| Hardware Type | Ethernet (1) | Network hardware type |
| Protocol Type | IPv4 (0x0800) | Address protocol being resolved |
| Hardware Size | 6 bytes | MAC address length |
| Protocol Size | 4 bytes | IPv4 address length |
| Opcode | Request (1) | Identifies an ARP request |
| Sender MAC | Kali MAC address | MAC address of the requesting device |
| Sender IP | 192.168.0.14 | IP address of the requesting device |
| Target MAC | 00:00:00:00:00:00 | Unknown MAC address |
| Target IP | 192.168.0.1 | IP address being resolved |

### Broadcast Communication

The Ethernet destination MAC address was set to ff:ff:ff:ff:ff:ff, allowing the frame to reach devices within the local broadcast domain.

The ARP target MAC address was set to 00:00:00:00:00:00 because the required MAC address was unknown.

The Ethernet destination determines who receives the frame, while the ARP target fields identify whose address is being requested.

### Packet Evidence

![ARP Request](screenshots/arp-request.png)

## 8. ARP Reply Analysis

**Packet Number:** 2633

**Captured Length:** 60 bytes

The default gateway recognised the requested IP address as its own and responded with its MAC address.

### Ethernet II Header

| Field | Observed Value |
|---|---|
| Source MAC | Gateway MAC address |
| Destination MAC | Kali MAC address |
| EtherType | 0x0806 |
| Communication Type | Unicast |

### ARP Header

| Field | Observed Value | Description |
|---|---|---|
| Hardware Type | Ethernet (1) | Network hardware type |
| Protocol Type | IPv4 (0x0800) | Address protocol being resolved |
| Hardware Size | 6 bytes | MAC address length |
| Protocol Size | 4 bytes | IPv4 address length |
| Opcode | Reply (2) | Identifies an ARP reply |
| Sender MAC | Gateway MAC address | Resolved MAC address |
| Sender IP | 192.168.0.1 | Gateway IP address |
| Target MAC | Kali MAC address | MAC address of the requesting device |
| Target IP | 192.168.0.14 | IP address of the requesting device |

### Unicast Communication

The router obtained the Kali machine's MAC address from the original ARP request.

Therefore, the router did not need to broadcast its response or perform another ARP resolution. It sent the ARP reply directly to the requesting device using unicast communication.

Following successful address resolution, the resolved gateway MAC address can be stored in the Kali machine's neighbour cache.

### Packet Evidence

![ARP Reply](screenshots/arp-reply.png)

## 9. ARP Communication Flow

```text
Kali PC                                  Default Gateway
192.168.0.14                             192.168.0.1
     |                                         |
     |---------- ARP Request (Broadcast) ----->|
     |        Who has 192.168.0.1?             |
     |                                         |
     |<--------- ARP Reply (Unicast) ----------|
     |        Gateway MAC address              |
     |                                         |
     |     Update neighbour cache              |
     |                                         |
     |---------- IP Communication ------------>|
```

## 10. ARP Request vs ARP Reply

| Parameter | ARP Request | ARP Reply |
|---|---|---|
| Opcode | 1 | 2 |
| Sender | Kali PC | Default Gateway |
| Target | Default Gateway | Kali PC |
| Sender IP | 192.168.0.14 | 192.168.0.1 |
| Target IP | 192.168.0.1 | 192.168.0.14 |
| Communication | Broadcast | Unicast |
| Destination MAC | Broadcast MAC | Kali MAC |
| Purpose | Discover MAC address | Provide MAC address |
| Captured Length | 42 bytes | 60 bytes |

## 11. Normal ARP vs Gratuitous ARP

| Parameter | Normal ARP | Gratuitous ARP |
|---|---|---|
| Purpose | Discover another device's MAC address | Announce its own address mapping |
| Trigger | Address resolution required | Unsolicited announcement |
| Target IP | Another device's IP | Sender's own IP in a typical announcement |
| Communication | Broadcast request and usually unicast reply | Generally broadcast |
| Response Required | Normally yes | Normally no |

## 12. Ethernet Frame Size Analysis

The ARP request was captured with a length of 42 bytes, while the ARP reply was captured with a length of 60 bytes.

| Component | ARP Request | ARP Reply |
|---|---|---|
| Ethernet II Header | 14 bytes | 14 bytes |
| ARP Message | 28 bytes | 28 bytes |
| Captured Padding | 0 bytes | 18 bytes |
| Total Captured Length | 42 bytes | 60 bytes |

Ethernet requires a minimum frame size of 64 bytes, including the 4-byte Frame Check Sequence (FCS).

The observed difference is consistent with the outgoing request being captured before Ethernet padding was added, while the incoming reply contained padding. The FCS was not included in these captured lengths.

## 13. Local vs External Network Communication

ARP operates within the local network and does not resolve the MAC addresses of remote internet devices directly.

### Local Communication

When communicating with a destination within the same directly connected subnet, the source device normally resolves the destination device's MAC address using ARP.

### External Communication

When communicating with a destination outside the local subnet, the source device consults its routing table and resolves the next-hop router's MAC address.

For example, when communicating with 8.8.8.8:

| Field | Value |
|---|---|
| Source IP | 192.168.0.14 |
| Destination IP | 8.8.8.8 |
| Source MAC | Kali MAC address |
| Destination MAC | Default Gateway MAC address |

The destination IP identifies the ultimate network destination, while the destination MAC identifies the next device responsible for forwarding the Ethernet-encapsulated traffic.

This section describes expected protocol behaviour; a separate external traffic experiment will be documented after verification.

## 14. Investigation Observations

| Metric | Observed Value |
|---|---|
| Total Captured Packets | 3448 |
| Displayed ARP Packets | 3 |
| ARP Announcements | 1 |
| ARP Requests in Experiment | 1 |
| ARP Replies in Experiment | 1 |
| ARP Response Time | Approximately 0.453 ms |
| Reported Dropped Packets | 0 |

The captured request and reply demonstrated successful address resolution between the Kali machine and the default gateway.

## 15. Security Implications

ARP does not provide built-in authentication or cryptographic verification of IP-to-MAC address mappings.

This may introduce several security risks:

### ARP Spoofing

Forged ARP messages are used to associate an IP address with an incorrect MAC address.

### ARP Cache Poisoning

A device's neighbour cache is manipulated to contain fraudulent IP-to-MAC mappings.

### Man-in-the-Middle Attacks

Traffic may be redirected through an unauthorised intermediary, potentially allowing interception or manipulation.

### Denial of Service

Incorrect address mappings may prevent devices from communicating with legitimate network destinations.

### Potential Indicators of Suspicious ARP Activity

- Unexpected changes in the gateway's MAC address.
- Multiple MAC addresses claiming the same IP address.
- Unusually frequent ARP announcements.
- Repeated unsolicited ARP replies.
- Conflicting IP-to-MAC address mappings.

These indicators require contextual investigation and do not independently confirm an attack.

Understanding normal ARP behaviour establishes a baseline for future threat detection investigations.

## 16. Tools and Technologies Used

- Kali Linux
- Wireshark
- Linux Networking Utilities
- Ethernet
- IPv4
- Address Resolution Protocol
- Git and GitHub

## 17. Skills Developed

- Network discovery
- Packet capturing and inspection
- Wireshark display filtering
- Ethernet frame analysis
- ARP request and reply analysis
- Gratuitous ARP analysis
- Broadcast and unicast communication
- IP-to-MAC address resolution
- Routing fundamentals
- Network security analysis
- Technical investigation documentation

## 18. Conclusion

The investigation successfully demonstrated the operation of Address Resolution Protocol within a physical network environment.

A broadcast ARP request and corresponding unicast ARP reply were captured and analysed, confirming successful address resolution between the Kali machine and its default gateway.

An additional Gratuitous ARP announcement was examined to understand unsolicited address advertisement and its security significance.

No clear evidence of malicious ARP activity was identified within the examined packets.

The findings establish a foundation for subsequent network protocol analysis and security threat detection.

---

**Author:** Romit Chaudhuri

**Project:** Network Traffic Analysis and Threat Detection Using Wireshark

**Module:** 02 — Network Discovery

**Investigation Status:** ARP Analysis Completed; ICMP Analysis Pending

## Packet Capture Verification and Evidence Integrity

The filtered ARP packets were exported into a PCAPNG file for offline analysis and evidence preservation.

The capture file was verified using the capinfos utility.

| Parameter | Observed Value |
|---|---|
| File Name | arp.pcapng |
| File Format | PCAPNG |
| Encapsulation | Ethernet |
| Total Packets | 3 |
| File Size | 596 bytes |
| Packet Data Size | 162 bytes |
| Capture Duration | 202.833 seconds |
| Timestamp Precision | Nanoseconds |
| Capture Interface | eth0 |
| Strict Time Order | True |
| Capture Application | Dumpcap 4.6.6 |

### SHA-256 Evidence Hash

```text
a93063dc34980a555f42bd9ada1fe5a999849d4d56e29962ed1c0cad25dcd102
```

The SHA-256 hash provides a reference fingerprint for verifying the integrity of the original capture file during subsequent analysis.

Raw packet capture evidence is maintained locally and excluded from public version control to protect sensitive network information.

# Part II — ICMP Network Connectivity Analysis

## Objective

To investigate internal and external network connectivity using Internet Control Message Protocol (ICMP), analyse packet behaviour and compare network performance.

## 1. Internet Control Message Protocol

ICMP is a Network Layer protocol primarily used for network diagnostics, connectivity verification and error reporting.

Unlike TCP and UDP, ICMP does not establish transport-layer connections or use port numbers.

### Common ICMP Message Types

| Type | Description |
|---|---|
| 0 | Echo Reply |
| 3 | Destination Unreachable |
| 8 | Echo Request |
| 11 | Time Exceeded |

The ping utility uses ICMP Echo Request and Echo Reply messages to verify network connectivity and measure round-trip time.

## 2. Internal Network Connectivity Investigation

### Methodology

Packet capturing was initiated on the eth0 interface. Four ICMP Echo Requests were generated towards the default gateway.

### Command Executed

```bash
ping -c 4 192.168.0.1
```

### Display Filter

```text
icmp
```

### Packet Analysis

| Field | Echo Request | Echo Reply |
|---|---|---|
| Source IP | 192.168.0.14 | 192.168.0.1 |
| Destination IP | 192.168.0.1 | 192.168.0.14 |
| ICMP Type | 8 | 0 |
| ICMP Code | 0 | 0 |
| TTL | 64 | 30 |
| Sequence Numbers | 1–4 | 1–4 |

### Packet Evidence

![Internal ICMP Overview](screenshots/icmp-internal-overview.png)

![Internal Echo Request](screenshots/icmp-internal-request.png)

![Internal Echo Reply](screenshots/icmp-internal-reply.png)

### Performance Results

| Sequence Number | Round Trip Time |
|---|---:|
| 1 | 1.849037 ms |
| 2 | 1.454794 ms |
| 3 | 1.406623 ms |
| 4 | 1.650868 ms |

- Echo Requests: 4
- Echo Replies: 4
- Observed packet loss: 0%
- Minimum RTT: 1.407 ms
- Maximum RTT: 1.849 ms
- Average RTT: 1.590 ms

### Observation

All four ICMP Echo Requests received corresponding replies. The low round-trip times demonstrated successful communication between the Kali machine and its default gateway.

## 3. External Network Connectivity Investigation

### Methodology

Packet capturing was initiated on the Ethernet interface. The gateway's cached neighbour entry was removed to allow fresh ARP resolution when required.

Four ICMP Echo Requests were then generated towards Google's public DNS server at 8.8.8.8.

### Commands Executed

```bash
sudo ip neigh del 192.168.0.1 dev eth0
ping -c 4 8.8.8.8
```

### Display Filters

```text
arp || icmp
```

```text
icmp && ip.addr == 8.8.8.8
```

### Packet Analysis

| Field | Echo Request | Echo Reply |
|---|---|---|
| Source IP | 192.168.0.14 | 8.8.8.8 |
| Destination IP | 8.8.8.8 | 192.168.0.14 |
| ICMP Type | 8 | 0 |
| ICMP Code | 0 | 0 |
| TTL | 64 | 119 |
| Sequence Numbers | 1–4 | 1–4 |

### Packet Evidence

![External ICMP Overview](screenshots/icmp-external-overview.png)

![External Echo Request](screenshots/icmp-external-request.png)

![External Echo Reply](screenshots/icmp-external-reply.png)

### Performance Results

| Sequence Number | Round Trip Time |
|---|---:|
| 1 | 36.232341 ms |
| 2 | 36.004467 ms |
| 3 | 35.999625 ms |
| 4 | 36.024122 ms |

- Echo Requests: 4
- Echo Replies: 4
- Observed packet loss: 0%
- Minimum RTT: 36.000 ms
- Maximum RTT: 36.232 ms
- Average RTT: 36.065 ms

### Observation

All four ICMP Echo Requests received corresponding replies from the external destination, demonstrating successful external connectivity.

The external destination exhibited higher latency than the internal gateway because communication involved additional network infrastructure beyond the local network.

## 4. Internal vs External Communication

| Parameter | Internal | External |
|---|---|---|
| Destination IP | 192.168.0.1 | 8.8.8.8 |
| Total ICMP Packets | 8 | 8 |
| Echo Requests | 4 | 4 |
| Echo Replies | 4 | 4 |
| Request TTL | 64 | 64 |
| Reply TTL | 30 | 119 |
| Average RTT | 1.590 ms | 36.065 ms |
| Observed Packet Loss | 0% | 0% |

External communication exhibited approximately 22.7 times the average round-trip time of internal communication during this experiment.

## 5. Relationship Between ARP and ICMP

ARP and ICMP serve different purposes but work together during network communication.

ARP resolves the MAC address required for local Ethernet frame delivery, while ICMP provides connectivity testing and diagnostic functionality.

For internal communication with the default gateway, both the destination IP and destination MAC belong to the router.

For external communication, the destination IP belongs to the remote destination, while the outgoing Ethernet destination MAC belongs to the next-hop router.

The source and destination IP addresses were verified through packet analysis. Ethernet addressing follows the expected next-hop forwarding behaviour.

## 6. ICMP Header Analysis

### Type and Code

The Type field identifies the ICMP message category, while the Code field provides additional information about that message.

- Type 8, Code 0: Echo Request
- Type 0, Code 0: Echo Reply

### Identifier

The identifier helps associate Echo Replies with the corresponding ping process.

### Sequence Number

The sequence number identifies individual requests and their corresponding replies.

All four sequence numbers were successfully matched in both investigations.

### Checksum

The ICMP checksum provides error detection for the ICMP message.

### Time to Live

TTL is an IPv4 header field that limits how long a packet can circulate through routed networks.

Routers decrement the TTL during packet forwarding. A router may generate an ICMP Time Exceeded message when the TTL expires.

The observed outgoing TTL was 64 in both experiments. Incoming TTL values were 30 and 119 for internal and external communication respectively.

Exact hop counts cannot be determined without knowing the originating devices' initial TTL values.

### Round Trip Time

RTT represents the elapsed time between an Echo Request and its corresponding Echo Reply.

The observed RTT values were extracted from the packet captures using TShark.

## 7. Command-Line Packet Analysis Using TShark

TShark was used to extract structured packet information from saved PCAPNG files.

The extracted fields included:

- Frame number
- Source IP address
- Destination IP address
- IPv4 TTL
- ICMP message type
- ICMP sequence number
- ICMP response time

This enabled quantitative comparison of internal and external network communication.

### Command Evidence

![ARP Commands](screenshots/arp-commands.png)

![ICMP Commands](screenshots/icmp-commands.png)

## 8. Packet Capture Evidence

| Capture File | Description |
|---|---|
| arp.pcapng | ARP request, reply and announcement |
| icmp-internal.pcapng | Internal gateway connectivity |
| icmp-external.pcapng | External network connectivity |

Raw packet captures are maintained locally and excluded from public version control to protect sensitive network information.

## 9. Security Implications

Although ICMP is a legitimate diagnostic protocol, unusual ICMP traffic may be associated with:

- Network reconnaissance
- ICMP flooding
- Unusual ICMP payloads
- Covert communication and tunnelling
- Network availability issues

Potential detection indicators include unusually high packet frequency, unexpected destinations, abnormal payload sizes and repetitive ICMP activity.

These indicators require further investigation and do not independently establish malicious activity.

The controlled traffic generated during this investigation establishes a reference for normal ICMP behaviour.

## 10. Final Module Conclusion

The network discovery investigation successfully demonstrated ARP address resolution, Gratuitous ARP announcements, internal connectivity and external connectivity.

Both ICMP experiments recorded four Echo Requests and four corresponding Echo Replies, with no missing responses in the analysed captures.

The investigation established an understanding of Ethernet communication, IP addressing, routing, TTL, ICMP sequence matching and network latency.

These findings provide a foundation for subsequent network protocol analysis and security threat detection.

**Module Status: Completed**
