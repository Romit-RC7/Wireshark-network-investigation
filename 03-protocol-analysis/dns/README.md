# Module 03.3 — Domain Name System (DNS) Analysis

## 1. Objective

To investigate DNS resolution, analyse DNS query and response structures, examine different resource record types, evaluate response times and understand the security significance of DNS communication.

## 2. Lab Environment

| Parameter | Value |
|---|---|
| Operating System | Kali Linux |
| Environment | Physical Machine |
| Network Interface | eth0 |
| Client IP | 192.168.0.14 |
| DNS Resolver | 8.8.8.8 |
| Client Port | 55002 |
| Server Port | 53 |
| Transport Protocol | UDP |
| Application Protocol | DNS |
| Queried Domain | google.com |
| Wireshark Version | 4.6.6 |
| Investigation Date | December 30, 2026 |

## 3. Introduction to DNS

The Domain Name System is a distributed, hierarchical naming system used to resolve domain names and retrieve information associated with network resources.

DNS enables applications to communicate using human-readable domain names instead of requiring users to remember IP addresses.

DNS commonly uses UDP and TCP port 53.

## 4. DNS Resolution Process

1. A client constructs a DNS query.
2. The query is transmitted to a DNS resolver.
3. The resolver checks its cached records.
4. If necessary, the resolver obtains information from other DNS servers.
5. The resolver returns the requested records or an appropriate response code.
6. The client receives and processes the response.

Only the communication between the Kali machine and the public DNS resolver was directly observed during this investigation.

## 5. DNS Record Types

| Record | Numeric Type | Purpose |
|---|---:|---|
| A | 1 | IPv4 address |
| NS | 2 | Name server |
| CNAME | 5 | Canonical name or alias |
| SOA | 6 | DNS zone administrative information |
| PTR | 12 | Reverse DNS mapping |
| MX | 15 | Mail exchange server |
| TXT | 16 | Text information |
| AAAA | 28 | IPv6 address |

The practical investigation focused on A, AAAA, MX and NS records.

## 6. Investigation Methodology

- Initiated packet capturing on eth0.
- Generated four DNS queries using dig.
- Assigned source port 55002 to isolate controlled traffic.
- Applied a DNS and UDP port-based display filter.
- Examined DNS transactions and resource records.
- Exported the relevant packets.
- Verified capture metadata using capinfos.
- Extracted structured DNS fields using TShark.

### Commands Executed

```bash
dig -4 -b 192.168.0.14#55002 @8.8.8.8 google.com A

dig -4 -b 192.168.0.14#55002 @8.8.8.8 google.com AAAA

dig -4 -b 192.168.0.14#55002 @8.8.8.8 google.com MX

dig -4 -b 192.168.0.14#55002 @8.8.8.8 google.com NS
```

### Primary Display Filter

```text
dns && udp.port == 55002
```

Detailed explanations are available in the [DNS Command Reference](COMMANDS.md).

## 7. Captured Packet Overview

Eight relevant DNS packets were isolated, representing four queries and their corresponding responses.

| Original Request | Original Response | Exported Frames | Record | Transaction ID |
|---|---|---|---|---|
| 1337 | 1338 | 1–2 | A | 0x97fe |
| 1475 | 1476 | 3–4 | AAAA | 0x1526 |
| 1570 | 1571 | 5–6 | MX | 0x5fb7 |
| 1685 | 1686 | 7–8 | NS | 0x1106 |

### Packet Evidence

![DNS Overview](screenshots/dns-overview.png)

## 8. DNS Header Structure

The standard DNS message header has a fixed length of 12 bytes.

| Field | Size | Purpose |
|---|---|---|
| Transaction ID | 16 bits | Associates queries and responses |
| Flags | 16 bits | Provides DNS control information |
| Question Count | 16 bits | Number of questions |
| Answer Count | 16 bits | Number of answer records |
| Authority Count | 16 bits | Number of authority records |
| Additional Count | 16 bits | Number of additional records |

The DNS header is followed by the question, answer, authority and additional sections as applicable.

## 9. DNS Query Analysis

The first query requested IPv4 address records for google.com.

| Field | Observed Value |
|---|---|
| Original Frame | 1337 |
| Exported Frame | 1 |
| Transaction ID | 0x97fe |
| Flags | 0x0120 |
| Message Type | Standard Query |
| Questions | 1 |
| Answer Records | 0 |
| Authority Records | 0 |
| Additional Records | 1 |
| Query Name | google.com |
| Query Type | A |
| UDP Source Port | 55002 |
| UDP Destination Port | 53 |

The additional record contained an EDNS OPT record, supporting extended DNS capabilities.

### Packet Evidence

![DNS Query](screenshots/dns-query.png)

## 10. DNS Transaction ID

The DNS transaction ID helps associate responses with their corresponding queries.

All four captured transactions contained matching identifiers.

| Record | Query ID | Response ID | Result |
|---|---|---|---|
| A | 0x97fe | 0x97fe | Matched |
| AAAA | 0x1526 | 0x1526 | Matched |
| MX | 0x5fb7 | 0x5fb7 | Matched |
| NS | 0x1106 | 0x1106 | Matched |

Transaction identifiers, endpoint information and question details support response correlation and validation.

## 11. DNS Flags and Response Codes

### Important DNS Flags

| Flag | Meaning |
|---|---|
| QR | Query or Response |
| AA | Authoritative Answer |
| TC | Truncated Response |
| RD | Recursion Desired |
| RA | Recursion Available |
| AD | Authenticated Data |
| CD | Checking Disabled |

### Common Response Codes

| RCODE | Name | Meaning |
|---|---|---|
| 0 | NOERROR | No error reported |
| 1 | FORMERR | Format error |
| 2 | SERVFAIL | Server failure |
| 3 | NXDOMAIN | Domain does not exist |
| 5 | REFUSED | Query refused |

All four observed responses returned RCODE 0, with at least one answer record.

## 12. A Record Investigation

A records map domain names to IPv4 addresses.

| Parameter | Observed Value |
|---|---|
| Query Type | 1 |
| Transaction ID | 0x97fe |
| Answer Count | 6 |
| TTL | 119 seconds |
| Response Time | 2.898236 ms |
| Example Answer | 142.250.143.138 |

The resolver returned six IPv4 address records for google.com.

![DNS A Response](screenshots/dns-a-response.png)

## 13. AAAA Record Investigation

AAAA records map domain names to IPv6 addresses.

| Parameter | Observed Value |
|---|---|
| Query Type | 28 |
| Transaction ID | 0x1526 |
| Answer Count | 4 |
| TTL | 120 seconds |
| Response Time | 8.569179 ms |

The resolver returned four IPv6 address records.

An AAAA record can be queried using IPv4 transport, as demonstrated in this investigation.

![DNS AAAA Response](screenshots/dns-aaaa-response.png)

## 14. MX Record Investigation

Mail Exchange records identify mail servers associated with a domain.

| Parameter | Observed Value |
|---|---|
| Query Type | 15 |
| Transaction ID | 0x5fb7 |
| Answer Count | 1 |
| TTL | 300 seconds |
| Mail Server | smtp.google.com |
| Preference | 10 |
| Response Time | 31.366513 ms |

The preference value is used when selecting among available mail servers, with lower values generally preferred.

![DNS MX Response](screenshots/dns-mx-response.png)

## 15. NS Record Investigation

Name Server records identify servers designated to provide authoritative DNS information for a domain.

| Parameter | Observed Value |
|---|---|
| Query Type | 2 |
| Transaction ID | 0x1106 |
| Answer Count | 4 |
| TTL | 69813 seconds |
| Response Time | 2.473283 ms |

The resolver returned four name server records, including ns3.google.com.

![DNS NS Response](screenshots/dns-ns-response.png)

## 16. DNS TTL Analysis

DNS Time to Live specifies how long a resource record may be cached before it must be refreshed.

| Record | Observed TTL | Duration |
|---|---:|---|
| A | 119 seconds | 1 minute 59 seconds |
| AAAA | 120 seconds | 2 minutes |
| MX | 300 seconds | 5 minutes |
| NS | 69813 seconds | 19 hours 23 minutes 33 seconds |

The observed values are the TTLs returned by the resolver and may represent remaining cache lifetimes.

NS records exhibited a substantially longer observed TTL than the other records.

### DNS TTL vs IPv4 TTL

| Parameter | DNS TTL | IPv4 TTL |
|---|---|---|
| Purpose | Controls cache lifetime | Limits packet forwarding |
| Unit | Seconds | Interpreted as a hop limit in practice |
| Location | DNS resource record | IPv4 header |
| Expiration | Record requires refresh | Packet may be discarded |

## 17. Response Time Analysis

| Record | Response Time |
|---|---:|
| A | 2.898236 ms |
| AAAA | 8.569179 ms |
| MX | 31.366513 ms |
| NS | 2.473283 ms |

### Performance Summary

- Total queries: 4
- Total responses: 4
- Successful responses: 4
- Total answer records: 15
- Minimum response time: 2.473283 ms
- Maximum response time: 31.366513 ms
- Average response time: 11.326803 ms

The MX query exhibited the highest observed response time, while the NS query exhibited the lowest.

These measurements represent individual observations. They do not establish that any particular DNS record type is inherently faster or slower.

## 18. DNS and Transport Protocols

The captured DNS messages were transported using UDP.

UDP did not establish a connection before sending the queries and responses.

DNS can also operate over TCP when required, including situations involving truncated UDP responses.

The relationship between the observed protocols was:

```text
DNS
 ↓
UDP
 ↓
IPv4
 ↓
Ethernet
```

## 19. Capture Evidence Verification

| Parameter | Observed Value |
|---|---|
| Filename | dns-communication.pcapng |
| File Format | PCAPNG |
| Encapsulation | Ethernet |
| Packet Count | 8 |
| File Size | 1612 bytes |
| Captured Data Size | 997 bytes |
| Capture Duration | 22.454389928 seconds |
| Average Packet Size | 124.62 bytes |
| Timestamp Precision | Nanoseconds |
| Capture Interface | eth0 |
| Strict Time Order | True |
| Capture Application | Dumpcap 4.6.6 |

The overall capture duration includes the intervals between manually executing the four DNS commands. It is not the combined DNS processing time.

## 20. Evidence Integrity

### SHA-256 Hash

```text
38071a13d6ff0aecd0769d8d9743bdc881287a2981e5f284a91445ac9cf66822
```

### SHA-1 Hash

```text
54b0ea8164349cabe0c00d2bef556bc8a9433932
```

The SHA-256 hash provides a reference fingerprint for evidence integrity verification.

Raw packet captures remain stored locally and excluded from public version control.

## 21. Security Implications

DNS analysis is important for defensive cybersecurity and incident investigation.

### DNS Spoofing and Cache Poisoning

Fraudulent DNS information may redirect clients towards unintended destinations.

### DNS Tunnelling

DNS queries and responses may be abused as a covert communication channel.

### DNS Amplification

UDP-based DNS services may be abused in reflection and amplification attacks.

### Potential Detection Indicators

- Unexpected DNS resolvers.
- Repeated NXDOMAIN responses.
- Unusually long or encoded domain names.
- Abnormal DNS query volumes.
- Suspicious domain destinations.
- Unexpected changes in DNS responses.

These indicators require additional contextual investigation and do not independently establish malicious activity.

No evidence of malicious activity was established in the controlled DNS exchange.

## 22. Skills Developed

- DNS packet capturing.
- DNS query and response analysis.
- DNS transaction correlation.
- DNS header and flag inspection.
- Resource record analysis.
- DNS TTL interpretation.
- Response time measurement.
- UDP-based application communication.
- Command-line DNS investigation using dig.
- TShark packet field extraction.
- Evidence integrity verification.

## 23. Conclusion

The investigation successfully demonstrated DNS communication through four different query types.

Eight DNS packets were captured and analysed, representing four queries, four successful responses and fifteen answer records.

Transaction identifiers, response codes, resource records, TTL values and response times were examined using Wireshark and TShark.

This investigation established a baseline for normal DNS communication and provides a foundation for subsequent suspicious DNS traffic investigations.

---

**Author:** Romit Chaudhuri

**Project:** Network Traffic Analysis and Threat Detection Using Wireshark

**Module:** 03.3 — DNS Analysis

**Status:** Completed

**Next Module:** 03.4 — DHCP Analysis
