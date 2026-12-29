# Module 03.4 — Dynamic Host Configuration Protocol (DHCP) Analysis

## 1. Objective

To investigate dynamic IP address allocation, analyse DHCP message structures, examine network configuration parameters and understand the DHCP request and acknowledgement process using Wireshark and TShark.

## 2. Lab Environment

| Parameter | Value |
|---|---|
| Operating System | Kali Linux |
| Environment | Physical Machine |
| Network Interface | eth0 |
| DHCP Server | 192.168.0.1 |
| Assigned Client IP | 192.168.0.14 |
| Client Port | 68 |
| Server Port | 67 |
| Transport Protocol | UDP |
| Application Protocol | DHCP |
| Wireshark Version | 4.6.6 |
| Investigation Date | December 30, 2026 |

## 3. Introduction to DHCP

Dynamic Host Configuration Protocol automatically provides network configuration information to client devices.

DHCP can provide:

- IPv4 addresses.
- Subnet masks.
- Default gateways.
- DNS server addresses.
- IP address lease durations.
- Domain names.
- Additional network configuration parameters.

DHCP operates at the Application Layer and uses UDP for transport.

## 4. DHCP DORA Process

A new DHCP address allocation typically involves four messages.

| Message | DHCP Message Type | Purpose |
|---|---:|---|
| Discover | 1 | Discover available DHCP servers |
| Offer | 2 | Offer an available IP address |
| Request | 3 | Request the selected IP address |
| Acknowledgement | 5 | Confirm address allocation |

### Standard Communication Flow

```text
DHCP Client                              DHCP Server
     |                                         |
     |--------- DHCP Discover ---------------->|
     |<-------- DHCP Offer --------------------|
     |--------- DHCP Request ----------------->|
     |<-------- DHCP ACK ----------------------|
     |                                         |
     |        Network Configuration            |
```

The full DORA sequence is presented for theoretical understanding. The practical investigation captured only DHCP Request and DHCP ACK messages because the client requested its previously known address.

## 5. Investigation Methodology

1. Identified the active Ethernet connection.
2. Started packet capturing on eth0.
3. Deactivated and reactivated the Ethernet connection.
4. Applied DHCP-related display filters.
5. Captured the DHCP Request and DHCP ACK.
6. Inspected Ethernet, IPv4, UDP and DHCP headers.
7. Analysed DHCP configuration options.
8. Exported the relevant packets to PCAPNG.
9. Verified capture metadata using capinfos.
10. Extracted detailed packet information using TShark.

### Traffic Generation

```bash
sudo nmcli connection down "Wired connection 1"; sleep 2; sudo nmcli connection up "Wired connection 1"
```

### Display Filter

```text
dhcp || udp.port == 67 || udp.port == 68
```

Detailed command explanations are available in the [DHCP Command Reference](COMMANDS.md).

## 6. Captured Packet Overview

Two relevant DHCP packets were isolated from the original capture.

| Original Frame | Exported Frame | Message | Transaction ID |
|---|---|---|---|
| 1379 | 1 | DHCP Request | 0x05e8e34e |
| 1380 | 2 | DHCP ACK | 0x05e8e34e |

### Packet Evidence

![DHCP Overview](screenshots/dhcp-overview.png)

## 7. Observed DHCP Communication

```text
Kali PC                                  DHCP Server
0.0.0.0                                  192.168.0.1
UDP 68                                   UDP 67
     |                                         |
     |--------- DHCP Request ----------------->|
     |       Requested IP: 192.168.0.14        |
     |       Broadcast                         |
     |                                         |
     |<-------- DHCP ACK ----------------------|
     |       Assigned IP: 192.168.0.14         |
     |       Unicast                           |
     |                                         |
     |       Network configuration confirmed   |
```

The client requested confirmation of a previously known IP address instead of initiating a new DHCP discovery process.

This behaviour is consistent with the DHCP INIT-REBOOT state described in RFC 2131.

## 8. DHCP Request Analysis

**Original Frame:** 1379

**Exported Frame:** 1

| Field | Observed Value |
|---|---|
| Ethernet Destination | Broadcast |
| Source IP | 0.0.0.0 |
| Destination IP | 255.255.255.255 |
| UDP Source Port | 68 |
| UDP Destination Port | 67 |
| BOOTP Message Type | Boot Request (1) |
| DHCP Message Type | Request (3) |
| Transaction ID | 0x05e8e34e |
| Hardware Type | Ethernet |
| Hardware Address Length | 6 bytes |
| Hops | 0 |
| BOOTP Flags | 0x0000 |
| Requested IP | 192.168.0.14 |
| UDP Length | 296 bytes |
| DHCP Payload | 288 bytes |
| Captured Frame Length | 330 bytes |

### Source and Destination Address

The client used 0.0.0.0 because it was requesting confirmation of its IP configuration.

The destination address was 255.255.255.255, allowing the request to be transmitted as a limited broadcast.

### Requested IP Address

DHCP Option 50 contained the previously known IP address, 192.168.0.14.

### Packet Evidence

![DHCP Request](screenshots/dhcp-request.png)

## 9. DHCP Request Options

| Option | Description | Observed Value |
|---:|---|---|
| 53 | DHCP Message Type | Request (3) |
| 61 | Client Identifier | Ethernet hardware address |
| 55 | Parameter Request List | 17 requested parameters |
| 57 | Maximum DHCP Message Size | 576 bytes |
| 50 | Requested IP Address | 192.168.0.14 |
| 12 | Host Name | kali |
| 255 | End | End of DHCP options |

### Parameter Request List

Option 55 specifies the network configuration parameters requested by the DHCP client.

The observed list contained 17 entries, including:

- Subnet mask.
- Time offset.
- DNS servers.
- Host name.
- Domain name.
- Interface MTU.
- Broadcast address.
- Default gateway.
- Static routes.
- Network Time Protocol servers.
- Domain search information.

Not every requested option was included in the server's response.

## 10. DHCP ACK Analysis

**Original Frame:** 1380

**Exported Frame:** 2

| Field | Observed Value |
|---|---|
| Ethernet Destination | Client MAC address |
| Source IP | 192.168.0.1 |
| Destination IP | 192.168.0.14 |
| UDP Source Port | 67 |
| UDP Destination Port | 68 |
| BOOTP Message Type | Boot Reply (2) |
| DHCP Message Type | ACK (5) |
| Transaction ID | 0x05e8e34e |
| Assigned IP Address | 192.168.0.14 |
| DHCP Server | 192.168.0.1 |
| Communication Type | Unicast |
| UDP Length | 300 bytes |
| DHCP Payload | 292 bytes |
| Captured Frame Length | 334 bytes |

The DHCP server acknowledged the client's request and confirmed its network configuration.

### Packet Evidence

![DHCP Acknowledgement](screenshots/dhcp-ack.png)

## 11. DHCP ACK Options

| Option | Description | Observed Value |
|---:|---|---|
| 53 | DHCP Message Type | ACK (5) |
| 54 | DHCP Server Identifier | 192.168.0.1 |
| 51 | IP Address Lease Time | 7200 seconds |
| 1 | Subnet Mask | 255.255.255.0 |
| 3 | Router | 192.168.0.1 |
| 6 | Domain Name Servers | 10.10.0.1, 8.8.8.8 |
| 15 | Domain Name | domain.name |
| 255 | End | End of DHCP options |

The server supplied both DNS resolver addresses and routing information in addition to confirming the IPv4 address.

## 12. Assigned Network Configuration

| Parameter | Assigned Value |
|---|---|
| IPv4 Address | 192.168.0.14 |
| Subnet Mask | 255.255.255.0 |
| Prefix Length | /24 |
| Network Address | 192.168.0.0/24 |
| Default Gateway | 192.168.0.1 |
| DHCP Server | 192.168.0.1 |
| DNS Server 1 | 10.10.0.1 |
| DNS Server 2 | 8.8.8.8 |
| Lease Duration | 2 hours |

This configuration is consistent with the network environment documented during Module 1.

## 13. DHCP Lease Duration

DHCP assigns IP addresses for a specified lease period.

The observed lease duration was:

```text
7200 seconds = 120 minutes = 2 hours
```

During the lease lifecycle, a client normally attempts to renew its configuration before the lease expires.

Important DHCP timers include:

- T1 — Renewal time.
- T2 — Rebinding time.
- Lease expiration time.

Options 58 and 59, representing explicit T1 and T2 values, were not present in the captured ACK. Therefore, exact client renewal and rebinding behaviour was not directly verified.

## 14. Transaction ID Analysis

Both messages contained the same transaction identifier.

| Message | Transaction ID |
|---|---|
| DHCP Request | 0x05e8e34e |
| DHCP ACK | 0x05e8e34e |

The matching transaction identifier associates the response with the corresponding request.

The client hardware address also remained consistent across the two messages.

## 15. Broadcast vs Unicast Communication

| Parameter | DHCP Request | DHCP ACK |
|---|---|---|
| Source IP | 0.0.0.0 | 192.168.0.1 |
| Destination IP | 255.255.255.255 | 192.168.0.14 |
| Ethernet Destination | Broadcast | Client MAC |
| Communication | Broadcast | Unicast |

The BOOTP flags field was 0x0000 in both messages.

An unset BOOTP broadcast flag indicates that the client can receive a unicast reply. It does not mean that the outgoing DHCP Request itself must be unicast.

## 16. Packet Structure Analysis

| Component | DHCP Request | DHCP ACK |
|---|---:|---:|
| Ethernet Header | 14 bytes | 14 bytes |
| IPv4 Header | 20 bytes | 20 bytes |
| UDP Header | 8 bytes | 8 bytes |
| DHCP Payload | 288 bytes | 292 bytes |
| Total Frame Length | 330 bytes | 334 bytes |

### Total Captured Data

```text
330 + 334 = 664 bytes
```

Both DHCP messages were transported using UDP without a transport-layer handshake.

## 17. Response Time Analysis

| Parameter | Observed Value |
|---|---|
| Request Timestamp | 01:05:19.105236404 |
| ACK Timestamp | 01:05:19.106294569 |
| Response Interval | 0.001058165 seconds |
| Response Interval | 1.058165 milliseconds |

The short observed interval is consistent with communication between the client and a DHCP server on the local network.

This measurement represents the captured Request-to-ACK interval rather than the complete network reconnection duration.

## 18. Packet Capture Verification

| Parameter | Observed Value |
|---|---|
| Filename | dhcp-communication.pcapng |
| File Format | PCAPNG |
| Encapsulation | Ethernet |
| Packet Count | 2 |
| File Size | 1068 bytes |
| Captured Data Size | 664 bytes |
| Capture Duration | 0.001058165 seconds |
| Average Packet Size | 332 bytes |
| Timestamp Precision | Nanoseconds |
| Capture Interface | eth0 |
| Strict Time Order | True |
| Capture Application | Dumpcap 4.6.6 |

## 19. Evidence Integrity

### SHA-256 Hash

```text
e4ae5425c60e15ec91b6c2868f8954ba8b64a026c65349ec1083f05cf15e44e0
```

### SHA-1 Hash

```text
3e6f17ef4a736d74fa7ec796f82bb5dfac9e81d0
```

The SHA-256 fingerprint provides a reference for verifying the integrity of the saved evidence.

Raw packet captures are retained locally and excluded from public version control.

## 20. Security Implications

DHCP is an important protocol for defensive network security monitoring.

### Rogue DHCP Servers

Unauthorised DHCP servers may distribute incorrect IP configuration, gateway information or DNS server addresses.

### DHCP Starvation

Excessive or fraudulent address allocation requests may exhaust available DHCP address pools, disrupting legitimate network access.

### DNS and Gateway Manipulation

Incorrect DHCP-provided DNS servers or gateways may redirect users towards unintended network destinations.

### Potential Detection Indicators

- DHCP responses from unexpected server addresses.
- Multiple unexpected DHCP servers.
- Unauthorised changes in default gateway values.
- Unexpected DNS server assignments.
- Unusual volumes of DHCP requests.
- Abnormal address allocation patterns.

### Defensive Measures

- DHCP snooping on supported managed switches.
- Monitoring authorised DHCP servers.
- Reviewing gateway and DNS configuration changes.
- Network segmentation.
- Establishing normal DHCP traffic baselines.

The observed DHCP exchange was consistent with legitimate network configuration. No malicious DHCP activity was established.

## 21. Skills Developed

- DHCP packet capturing.
- DORA process understanding.
- DHCP INIT-REBOOT analysis.
- Dynamic IPv4 address allocation.
- DHCP transaction correlation.
- Broadcast and unicast communication analysis.
- DHCP option inspection.
- IP lease duration analysis.
- DNS and gateway configuration verification.
- Command-line packet analysis.
- PCAPNG evidence integrity verification.
- Defensive network security documentation.

## 22. Conclusion

The investigation successfully demonstrated DHCP address confirmation and automatic network configuration within a physical Kali Linux environment.

A DHCP Request and corresponding DHCP ACK were captured and analysed.

The DHCP server confirmed the previously known IPv4 address, assigned a two-hour lease and provided subnet mask, default gateway and DNS server information.

Although the complete DORA exchange was not captured, the observed Request–ACK communication demonstrated valid DHCP behaviour consistent with the INIT-REBOOT state.

The findings provide a foundation for understanding network configuration and identifying suspicious DHCP activity during defensive security investigations.

---

**Author:** Romit Chaudhuri

**Project:** Network Traffic Analysis and Threat Detection Using Wireshark

**Module:** 03.4 — DHCP Analysis

**Status:** Completed

**Next Module:** 03.5 — HTTP Analysis
