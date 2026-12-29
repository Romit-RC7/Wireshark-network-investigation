# Module 03.1 — Transmission Control Protocol (TCP) Analysis

## 1. Objective

To investigate the complete TCP communication lifecycle, including connection establishment, data transmission, acknowledgement mechanisms, connection termination, flow control and error recovery using Wireshark.

## 2. Lab Environment

| Parameter | Value |
|---|---|
| Operating System | Kali Linux |
| Environment | Physical Machine |
| Network Interface | eth0 |
| Client IP | 192.168.0.14 |
| Default Gateway | 192.168.0.1 |
| Analysis Tool | Wireshark 4.6.6 |
| Traffic Generation Tool | cURL |
| Application Protocol | HTTPS |
| Transport Protocol | TCP |
| Investigation Dates | 27–28 December 2026 |

## 3. Transmission Control Protocol

Transmission Control Protocol is a connection-oriented Transport Layer protocol that provides reliable and ordered byte-stream communication between network applications.

### Characteristics

- Connection-oriented communication
- Reliable data delivery
- Full-duplex communication
- Sequence numbering
- Cumulative acknowledgements
- Flow control
- Congestion control
- Error detection
- Retransmission of missing data
- Graceful connection termination

## 4. Investigation Methodology

Two controlled HTTPS connections were generated using cURL with specific local TCP ports.

| Parameter | First Capture | Second Capture |
|---|---|---|
| Date | 27 December 2026 | 28 December 2026 |
| Client Port | 45000 | 55000 |
| Server IP | 142.250.146.138 | 142.251.106.138 |
| Server Port | 443 | 443 |
| Observed SNI | google.com | google.com |

Dedicated source ports were used to isolate controlled traffic from unrelated browser connections.

The first capture was used primarily for handshake and header analysis. The second capture was used for data transmission, acknowledgement and connection behaviour analysis.

## 5. TCP Header Structure

A standard TCP header has a minimum size of 20 bytes and can include additional options.

| Field | Purpose |
|---|---|
| Source Port | Identifies the sending application endpoint |
| Destination Port | Identifies the receiving application endpoint |
| Sequence Number | Identifies byte positions within the TCP stream |
| Acknowledgement Number | Identifies the next expected sequence number |
| Data Offset | Specifies TCP header length |
| Flags | Controls TCP connection and communication behaviour |
| Window Size | Advertises available receive window |
| Checksum | Detects transmission errors |
| Urgent Pointer | Identifies urgent data when URG is set |
| Options | Provides additional TCP capabilities |

## 6. TCP Control Flags

| Flag | Hexadecimal Value | Purpose |
|---|---|---|
| FIN | 0x001 | Gracefully closes a communication direction |
| SYN | 0x002 | Establishes connections and synchronizes sequence numbers |
| RST | 0x004 | Resets or aborts a connection |
| PSH | 0x008 | Requests prompt delivery of data to the application |
| ACK | 0x010 | Indicates a valid acknowledgement |
| URG | 0x020 | Indicates a valid urgent pointer |
| ECE | 0x040 | Communicates congestion information |
| CWR | 0x080 | Indicates response to congestion notification |

## 7. TCP Three-Way Handshake

TCP establishes a connection through three messages:

1. SYN
2. SYN-ACK
3. ACK

### Captured Handshake

The following packets were observed during the first capture.

| Packet | Direction | Flags | Relative Seq | Relative ACK |
|---|---|---|---|---|
| 27 | Client to Server | SYN | 0 | Not applicable |
| 28 | Server to Client | SYN, ACK | 0 | 1 |
| 29 | Client to Server | ACK | 1 | 1 |

### Packet Evidence

![TCP Handshake](screenshots/tcp-handshake.png)

### 7.1 SYN Analysis

Packet 27 initiated the TCP connection.

| Field | Observed Value |
|---|---|
| Source Port | 45000 |
| Destination Port | 443 |
| Raw Sequence Number | 1156181173 |
| Relative Sequence Number | 0 |
| Next Sequence Number | 1 |
| Flags | 0x002 |
| TCP Header Length | 40 bytes |
| TCP Payload Length | 0 bytes |
| Window Size | 64240 bytes |
| MSS | 1460 bytes |
| TCP Options Length | 20 bytes |
| Frame Length | 74 bytes |

Although the SYN packet contains no application data, the SYN flag consumes one sequence number.

![SYN Packet](screenshots/tcp-syn.png)

### 7.2 SYN-ACK Analysis

Packet 28 acknowledged the client's connection request and synchronized the server's initial sequence number.

| Field | Observed Value |
|---|---|
| Source Port | 443 |
| Destination Port | 45000 |
| Raw Sequence Number | 2966858244 |
| Raw Acknowledgement Number | 1156181174 |
| Relative Sequence Number | 0 |
| Relative Acknowledgement Number | 1 |
| Flags | 0x012 |
| TCP Header Length | 40 bytes |
| Window Size | 65535 bytes |
| MSS | 1360 bytes |
| TCP Payload Length | 0 bytes |
| Frame Length | 74 bytes |

The acknowledgement number was calculated as:

`1156181173 + 1 = 1156181174`

![SYN-ACK Packet](screenshots/tcp-syn-ack.png)

### 7.3 ACK Analysis

Packet 29 completed connection establishment.

| Field | Observed Value |
|---|---|
| Source Port | 45000 |
| Destination Port | 443 |
| Raw Sequence Number | 1156181174 |
| Raw Acknowledgement Number | 2966858245 |
| Relative Sequence Number | 1 |
| Relative Acknowledgement Number | 1 |
| Flags | 0x010 |
| TCP Header Length | 32 bytes |
| TCP Payload Length | 0 bytes |
| Frame Length | 66 bytes |

The client acknowledged the server's SYN:

`2966858244 + 1 = 2966858245`

![ACK Packet](screenshots/tcp-ack.png)

## 8. Raw and Relative Sequence Numbers

TCP endpoints maintain independent sequence numbers.

Raw sequence numbers are the actual values transmitted in TCP headers. Wireshark uses relative sequence numbers to simplify packet analysis.

SYN and FIN each consume one sequence number. A pure ACK without payload does not consume a sequence number.

Sequence numbers track bytes rather than individual packets.

## 9. Maximum Segment Size

MSS specifies the maximum TCP payload size an endpoint advertises it can receive in a segment, subject to other transmission constraints.

| Endpoint | Advertised MSS |
|---|---|
| Client | 1460 bytes |
| Server | 1360 bytes |

A conventional Ethernet MTU of 1500 bytes accommodates an IPv4 header of 20 bytes, a minimum TCP header of 20 bytes and a TCP payload of 1460 bytes.

Additional TCP options and path constraints can reduce the transmitted payload size.

## 10. TCP Window Scaling

The TCP window field is 16 bits long, allowing a maximum unscaled window of 65535 bytes.

Window scaling allows larger receive windows to be advertised.

In packet 29 of the first capture:

| Parameter | Observed Value |
|---|---|
| Raw Window Field | 63 |
| Scaling Factor | 1024 |
| Scale Shift | 10 |
| Calculated Receive Window | 64512 bytes |

Calculation:

`63 × 2^10 = 64512 bytes`

Window scaling is negotiated during connection establishment and applied to subsequent window advertisements.

## 11. TCP Options

The handshake included TCP options such as:

- Maximum Segment Size — Advertises receive segment size limits.
- SACK Permitted — Enables Selective Acknowledgement.
- Timestamps — Supports round-trip measurement and protection against old duplicate segments.
- Window Scale — Supports larger receive windows.
- No Operation — Provides option alignment.

## 12. TCP Data Transmission

Following connection establishment, TCP transports application-layer data as an ordered byte stream.

A second controlled connection was generated using local port 55000.

### Client-to-Server Communication

| Packet | Direction | Sequence | ACK | Payload |
|---|---|---|---|---|
| 85 | Client to Server | 1 | 1 | 1348 bytes |
| 86 | Client to Server | 1349 | 1 | 343 bytes |
| 87 | Server to Client | 1 | 1692 | 0 bytes |

The TCP values for packet 86 are derived from adjacent frame lengths and acknowledgement values.

The client transmitted 1691 bytes across two TCP segments carrying TLS handshake data.

The server acknowledged both segments cumulatively.

`1 + 1348 + 343 = 1692`

The acknowledgement number indicates that the receiver expects byte 1692 next.

![TCP Data Transmission](screenshots/tcp-data-transmission.png)

![Cumulative Acknowledgement](screenshots/tcp-cumulative-ack.png)

### Server-to-Client Communication

| Packet | Direction | Sequence | ACK | Payload |
|---|---|---|---|---|
| 90 | Server to Client | 1349 | 1692 | 1348 bytes |
| 91 | Client to Server | 1692 | 2697 | 0 bytes |
| 92 | Server to Client | 2697 | 1692 | 1348 bytes |
| 93 | Client to Server | 1692 | 4045 | 0 bytes |

The client's sequence number remained unchanged while transmitting pure acknowledgements.

Its acknowledgement number increased as additional server data was received.

## 13. Cumulative Acknowledgement

TCP acknowledgements indicate the next expected byte in the stream.

A single acknowledgement can acknowledge multiple previously received segments.

This reduces acknowledgement overhead and allows multiple segments to remain in transit simultaneously.

TCP can also use Selective Acknowledgement to report received blocks beyond a gap in the cumulative acknowledgement sequence.

## 14. Flow Control

Flow control prevents a fast sender from overwhelming a slow receiver.

The receiver advertises its available receive window through the TCP window field.

If the receiver advertises a zero window, the sender normally pauses new data transmission until additional receive space becomes available, while window probes may be used.

The advertised window and window scaling fields were examined during handshake analysis.

## 15. Congestion Control

Congestion control regulates transmission according to network conditions.

Unlike flow control, which protects the receiver, congestion control reduces the risk of overwhelming the network.

Common congestion control mechanisms include:

- Slow Start
- Congestion Avoidance
- Fast Retransmit
- Fast Recovery

The congestion window is maintained internally by the sender and is not directly transmitted as a TCP header field.

These mechanisms were studied conceptually during the investigation.

## 16. TCP Connection Termination

TCP supports independent closure of both communication directions.

A typical graceful termination involves:

1. FIN, ACK
2. ACK
3. FIN, ACK
4. ACK

A FIN indicates that the sender has finished transmitting data.

An RST indicates an abrupt connection reset rather than normal graceful closure.

FIN consumes one sequence number, while a pure ACK does not.

A FIN-ACK segment was observed in packet 107 of the second capture. Wireshark also classified this packet as out-of-order.

![TCP Connection Termination](screenshots/tcp-termination.png)

## 17. TCP Duplicate Acknowledgements

Duplicate acknowledgements occur when an endpoint repeats an acknowledgement number.

This may happen when segments are delayed, missing or received out of order.

Packet 100 of the second capture was identified as:

`TCP Dup ACK 87#1`

| Field | Observed Value |
|---|---|
| Source Port | 443 |
| Destination Port | 55000 |
| Sequence Number | 6278 |
| Acknowledgement Number | 1692 |
| Referenced Original ACK | Packet 87 |

The acknowledgement number remained unchanged.

Duplicate acknowledgements may contribute to TCP loss detection and retransmission decisions.

![TCP Duplicate ACK](screenshots/tcp-duplicate-ack.png)

## 18. TCP Retransmission

TCP retransmission occurs when previously transmitted data is sent again.

Possible causes include:

- Packet loss
- Network congestion
- Delayed acknowledgements
- Retransmission timeout
- Loss detection mechanisms

Packet 112 was classified by Wireshark as a TCP retransmission.

This packet belonged to a separate background TCP connection involving local port 37592, rather than the controlled port 55000 connection.

![TCP Retransmission](screenshots/tcp-retransmission.png)

## 19. Out-of-Order TCP Segments

Out-of-order segments occur when packets are observed in a sequence different from the expected TCP byte order.

TCP uses sequence numbers to reconstruct the original ordered byte stream.

Packet 107 was classified as an out-of-order FIN-ACK segment.

![TCP Out-of-Order](screenshots/tcp-out-of-order.png)

## 20. Missing and Unseen Segments

Wireshark identified additional TCP analysis events, including:

- TCP Previous Segment Not Captured
- TCP ACKed Unseen Segment

These observations suggest gaps or missing context within the captured TCP stream.

They may result from network conditions, packet reordering, incomplete captures or connections established before packet capturing began.

They do not independently establish actual network packet loss.

![TCP Missing Segment](screenshots/tcp-lost-segment.png)

## 21. TCP Analysis Flags

The following display filter was used to identify TCP diagnostic events:

`tcp.analysis.flags`

| Metric | Observed Value |
|---|---|
| Total Captured Packets | 210 |
| Packets Matching Port 55000 | 27 |
| Packets with TCP Analysis Flags Across Capture | 16 |
| Reported Dropped Packets | 0 |

The 16 flagged packets included both controlled and background TCP connections.

![TCP Analysis Flags](screenshots/tcp-analysis-flags.png)

## 22. TCP and TLS

The captured connections transported TLS 1.3 traffic over TCP.

TCP was responsible for reliable byte delivery, while TLS provided the cryptographic mechanisms required for secure application communication.

Observed TLS messages included:

- Client Hello
- Server Hello
- Change Cipher Spec
- Encrypted records

Detailed TLS analysis will be conducted separately during the HTTPS investigation.

## 23. Security Implications

Understanding normal TCP behaviour is essential for identifying abnormal network activity.

Relevant security investigation scenarios include:

- SYN flooding
- TCP port scanning
- Abnormal TCP flag combinations
- Excessive connection resets
- Repeated incomplete connections
- Unusual retransmission patterns
- Unexpected TCP communication

TCP diagnostic flags should be correlated with other evidence before concluding that malicious activity has occurred.

## 24. Packet Capture Evidence

| Capture | Purpose |
|---|---|
| tcp-connection.pcapng | Controlled TCP communication on port 55000 |
| tcp-analysis-flags.pcapng | Optional diagnostic packet collection |

Raw packet captures are maintained locally and excluded from public version control to protect sensitive network information.

Detailed commands and display filters are available in the [Command Reference](COMMANDS.md).

## 25. Skills Developed

- TCP packet capturing
- Three-way handshake analysis
- TCP header inspection
- Sequence and acknowledgement analysis
- MSS and window scaling analysis
- Data transmission analysis
- Cumulative acknowledgements
- TCP termination analysis
- Duplicate ACK identification
- Retransmission identification
- Out-of-order segment analysis
- Network troubleshooting
- Security investigation documentation

## 26. Conclusion

The investigation successfully demonstrated core TCP communication mechanisms through controlled network traffic and packet inspection.

Connection establishment, bidirectional data transmission, cumulative acknowledgements, receive window behaviour and termination-related packets were examined.

TCP diagnostic events were investigated across controlled and background network connections.

The findings establish a baseline for normal TCP behaviour and provide a foundation for subsequent protocol analysis and network threat detection.

---

**Author:** Romit Chaudhuri

**Project:** Network Traffic Analysis and Threat Detection Using Wireshark

**Module:** 03.1 — TCP Analysis

**Next Investigation:** UDP Analysis
