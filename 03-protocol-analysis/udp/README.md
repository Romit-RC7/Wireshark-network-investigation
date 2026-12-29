# Module 03.2 — User Datagram Protocol (UDP) Analysis

## 1. Objective

To investigate connectionless transport-layer communication, analyse UDP header fields, examine datagram transmission and compare UDP behaviour with previously investigated TCP communication.

## 2. Lab Environment

| Parameter | Value |
|---|---|
| Operating System | Kali Linux |
| Environment | Physical Machine |
| Network Interface | eth0 |
| Client IP | 192.168.0.14 |
| Server IP | 8.8.8.8 |
| Client Port | 55001 |
| Server Port | 53 |
| Transport Protocol | UDP |
| Application Protocol | DNS |
| Wireshark Version | 4.6.6 |
| Investigation Date | December 30, 2026 |

## 3. Introduction to UDP

User Datagram Protocol is a connectionless Transport Layer protocol that enables communication between application endpoints without establishing a connection beforehand.

### Characteristics

- Connectionless communication.
- Fixed 8-byte header.
- Datagram-based transmission.
- No built-in sequence numbering.
- No transport-layer acknowledgements.
- No automatic retransmission.
- No guaranteed delivery or ordering.
- No built-in flow control or congestion control.
- Low protocol overhead.

UDP is commonly used by applications that require timely communication or implement their own reliability mechanisms.

## 4. Common UDP Applications

| Protocol | Common UDP Port |
|---|---|
| DNS | 53 |
| DHCP Server | 67 |
| DHCP Client | 68 |
| TFTP | 69 |
| NTP | 123 |
| SNMP | 161 |
| QUIC | 443 |
| SSDP | 1900 |
| mDNS | 5353 |

Some of these protocols can also use other transport mechanisms.

## 5. Investigation Methodology

1. Started packet capturing on the eth0 interface.
2. Assigned a dedicated UDP source port to isolate controlled traffic.
3. Generated a DNS query using dig.
4. Applied a UDP port-based display filter.
5. Captured the DNS query and corresponding response.
6. Analysed UDP header fields and payload lengths.
7. Exported the relevant packets into a PCAPNG file.
8. Verified capture metadata using capinfos.
9. Extracted structured packet information using TShark.

### Command Executed

```bash
dig -4 -b 192.168.0.14#55001 @8.8.8.8 google.com A +notcp
```

### Display Filter

```text
udp.port == 55001
```

Detailed explanations are available in the [UDP Command Reference](COMMANDS.md).

## 6. Captured Communication

The original capture contained 1231 packets at the time of observation. Applying the controlled source-port filter isolated two relevant packets.

| Original Packet | Description |
|---|---|
| 377 | DNS query transmitted over UDP |
| 378 | DNS response transmitted over UDP |

After exporting the displayed packets, their frame numbers became 1 and 2.

### Communication Flow

```text
Kali PC                                  DNS Server
192.168.0.14                             8.8.8.8
Port 55001                               Port 53
     |                                       |
     |---------- UDP Datagram ------------->|
     |            DNS Query                  |
     |                                       |
     |<--------- UDP Datagram --------------|
     |            DNS Response               |
```

No transport-layer connection establishment or termination was required.

## 7. UDP Header Structure

The UDP header consists of four fields, each occupying 16 bits.

```text
+---------------------+---------------------+
|     Source Port     |  Destination Port   |
+---------------------+---------------------+
|       Length        |      Checksum       |
+---------------------+---------------------+
|                UDP Payload                |
+-------------------------------------------+
```

Total UDP header size:

```text
4 × 16 bits = 64 bits = 8 bytes
```

| Field | Purpose |
|---|---|
| Source Port | Identifies the sending application endpoint |
| Destination Port | Identifies the receiving application endpoint |
| Length | Specifies the total length of the UDP header and payload |
| Checksum | Provides datagram error detection |

## 8. UDP Request Analysis

**Original Frame:** 377

**Exported Frame:** 1

The Kali machine transmitted a DNS query requesting IPv4 address information for google.com.

| Field | Observed Value |
|---|---|
| Source IP | 192.168.0.14 |
| Destination IP | 8.8.8.8 |
| Source Port | 55001 |
| Destination Port | 53 |
| UDP Length | 59 bytes |
| UDP Header | 8 bytes |
| UDP Payload | 51 bytes |
| Checksum | 0xd112 |
| Checksum Status | Unverified |
| Frame Length | 93 bytes |

### Payload Calculation

```text
UDP Payload = UDP Length − UDP Header Length

59 − 8 = 51 bytes
```

### Ethernet Frame Structure

```text
Ethernet Header : 14 bytes
IPv4 Header     : 20 bytes
UDP Header      :  8 bytes
DNS Payload     : 51 bytes
--------------------------
Total           : 93 bytes
```

### Packet Evidence

![UDP Request](screenshots/udp-request.png)

## 9. UDP Response Analysis

**Original Frame:** 378

**Exported Frame:** 2

The DNS server returned a response to the requesting client using UDP.

| Field | Observed Value |
|---|---|
| Source IP | 8.8.8.8 |
| Destination IP | 192.168.0.14 |
| Source Port | 53 |
| Destination Port | 55001 |
| UDP Length | 143 bytes |
| UDP Header | 8 bytes |
| UDP Payload | 135 bytes |
| Checksum | 0xe7e5 |
| Frame Length | 177 bytes |

### Payload Calculation

```text
143 − 8 = 135 bytes
```

### Ethernet Frame Structure

```text
Ethernet Header :  14 bytes
IPv4 Header     :  20 bytes
UDP Header      :   8 bytes
DNS Payload     : 135 bytes
---------------------------
Total           : 177 bytes
```

The server used port 53 as its source port and returned the response to the client's port 55001.

### Packet Evidence

![UDP Response](screenshots/udp-response.png)

## 10. UDP Request vs Response

| Parameter | Request | Response |
|---|---|---|
| Sender | Kali PC | DNS Server |
| Source Port | 55001 | 53 |
| Destination Port | 53 | 55001 |
| UDP Length | 59 bytes | 143 bytes |
| Payload | 51 bytes | 135 bytes |
| Checksum | 0xd112 | 0xe7e5 |
| Frame Length | 93 bytes | 177 bytes |

The response carried more payload data than the request.

### Total Data Exchange

| Component | Total |
|---|---:|
| UDP Headers | 16 bytes |
| UDP Payload | 186 bytes |
| Combined UDP Length | 202 bytes |
| Ethernet and IPv4 Headers | 68 bytes |
| Total Captured Frame Data | 270 bytes |

## 11. UDP Connectionless Communication

Unlike TCP, UDP does not perform a three-way handshake before transmitting data.

There were no TCP-style:

- SYN packets.
- SYN-ACK packets.
- Transport-layer acknowledgements.
- Sequence numbers.
- FIN packets.
- Connection termination procedures.

The DNS response was generated at the application layer. It was not an acknowledgement generated by UDP.

This distinction demonstrates that applications can implement request-response communication over a connectionless transport protocol.

## 12. UDP Checksum Analysis

The UDP checksum provides error detection using information from the UDP header, payload and an IP pseudo-header.

The following checksum values were observed:

| Packet | Checksum |
|---|---|
| Request | 0xd112 |
| Response | 0xe7e5 |

Wireshark displayed the request checksum as Unverified. This indicates that checksum validation was not performed and does not independently establish corruption.

UDP does not automatically retransmit a datagram if corruption or packet loss occurs.

## 13. Response Time Analysis

| Parameter | Value |
|---|---|
| Earliest Packet Timestamp | 00:10:43.028123885 |
| Latest Packet Timestamp | 00:10:43.030667277 |
| Response Interval | 0.002543392 seconds |
| Response Interval | 2.543392 milliseconds |

The observed response interval includes network transmission and DNS server processing.

The successful exchange demonstrates that the DNS query was answered, but it does not establish guaranteed UDP delivery or the general performance superiority of UDP over TCP.

## 14. TCP vs UDP Comparison

| Parameter | TCP | UDP |
|---|---|---|
| OSI Layer | Transport | Transport |
| Connection Type | Connection-oriented | Connectionless |
| Minimum Header Size | 20 bytes | 8 bytes |
| Three-Way Handshake | Required | Not Required |
| Sequence Numbers | Available | Not Available |
| Transport Acknowledgements | Available | Not Available |
| Automatic Retransmission | Supported | Not Supported |
| Ordered Delivery | Guaranteed while connection succeeds | Not Guaranteed |
| Flow Control | Supported | Not Built-in |
| Congestion Control | Supported | Not Built-in |
| Communication Model | Byte Stream | Datagrams |
| Connection Termination | FIN or RST | Not Required |

### Practical Comparison

| Observed Metric | TCP Investigation | UDP Investigation |
|---|---:|---:|
| Captured Connection Packets | 27 | 2 |
| Capture Duration | 408.304 ms | 2.543 ms |
| Transport Payload | 9622 bytes | 186 bytes |
| Connection Establishment | Observed | Not Required |
| Connection Termination | Observed | Not Required |

The TCP experiment carried HTTPS/TLS communication, while the UDP experiment carried DNS communication.

Because the applications, destinations, payload sizes and operations differ, these measurements should not be interpreted as a controlled TCP-versus-UDP speed benchmark.

## 15. Packet Capture Verification

The exported capture was verified using capinfos.

| Parameter | Observed Value |
|---|---|
| File Name | udp-communication.pcapng |
| File Format | PCAPNG |
| Encapsulation | Ethernet |
| Packet Count | 2 |
| File Size | 676 bytes |
| Captured Data Size | 270 bytes |
| Capture Duration | 0.002543392 seconds |
| Average Packet Size | 135 bytes |
| Timestamp Precision | Nanoseconds |
| Capture Interface | eth0 |
| Strict Time Order | True |
| Capture Application | Dumpcap 4.6.6 |

## 16. Evidence Integrity

### SHA-256 Hash

```text
9b0eeb358dc1f4f5db9c55e090a2a813889c99b0abcecf6465a93f328ec6dde6
```

### SHA-1 Hash

```text
974ffba36112225aa47734ecb30e13f5b76e38d8
```

The SHA-256 fingerprint provides a reference for verifying future evidence integrity.

Raw packet captures remain stored locally and excluded from public version control.

## 17. Security Implications

UDP's connectionless nature introduces several security considerations.

### UDP Flooding

Unusually high volumes of UDP traffic may indicate denial-of-service activity.

### Reflection and Amplification

Certain UDP-based services may be abused to generate traffic towards spoofed source addresses.

### Suspicious Datagram Communication

Unexpected UDP destinations, unusual payload sizes and abnormal traffic frequency may require further investigation.

### Detection Considerations

- Abnormal UDP traffic volume.
- Communication with unexpected destinations or ports.
- Unusual request-response size ratios.
- Repetitive datagram transmission.
- Deviations from established network baselines.

These indicators require contextual investigation and do not independently confirm malicious activity.

No evidence of malicious activity was established within the controlled UDP exchange.

## 18. Skills Developed

- UDP packet capturing.
- Connectionless protocol analysis.
- Transport-layer header inspection.
- UDP source and destination port analysis.
- Datagram length calculation.
- Checksum interpretation.
- Application and transport-layer differentiation.
- TCP and UDP comparison.
- Command-line packet analysis.
- PCAPNG evidence verification.
- Technical investigation documentation.

## 19. Conclusion

The investigation successfully demonstrated connectionless UDP communication through a controlled DNS query and response.

Two UDP packets were captured and analysed, containing a combined UDP payload of 186 bytes.

The experiment demonstrated UDP header structure, datagram transmission, port-based communication and the absence of built-in connection establishment, acknowledgement and termination mechanisms.

The investigation provides a foundation for detailed DNS protocol analysis and subsequent defensive network security investigations.

---

**Author:** Romit Chaudhuri

**Project:** Network Traffic Analysis and Threat Detection Using Wireshark

**Module:** 03.2 — UDP Analysis

**Status:** Completed

**Next Module:** 03.3 — DNS Analysis
