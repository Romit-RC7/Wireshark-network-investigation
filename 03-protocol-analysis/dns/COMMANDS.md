# Module 03.3 — DNS Command Reference

## 1. DNS Query Commands

- `dig -4 -b 192.168.0.14#55002 @8.8.8.8 google.com A` — Requests IPv4 address records.
- `dig -4 -b 192.168.0.14#55002 @8.8.8.8 google.com AAAA` — Requests IPv6 address records.
- `dig -4 -b 192.168.0.14#55002 @8.8.8.8 google.com MX` — Requests mail exchange records.
- `dig -4 -b 192.168.0.14#55002 @8.8.8.8 google.com NS` — Requests name server records.

### Command Arguments

- `dig` — Domain Information Groper, used to query DNS servers.
- `-4` — Forces IPv4 transport.
- `-b` — Specifies the local source IP address and optional source port.
- `192.168.0.14#55002` — Defines the controlled client endpoint.
- `@8.8.8.8` — Specifies the destination DNS resolver.
- `google.com` — Specifies the queried domain.
- `A`, `AAAA`, `MX`, `NS` — Specify the requested DNS record type.

## 2. Additional dig Commands

- `dig google.com TXT` — Requests TXT records.
- `dig google.com SOA` — Requests Start of Authority records.
- `dig -x 8.8.8.8` — Performs a reverse DNS lookup.
- `dig google.com +short` — Displays abbreviated DNS results.
- `dig google.com +tcp` — Performs a DNS query over TCP.
- `dig google.com +notcp` — Initiates a DNS query over UDP.
- `dig google.com +norecurse` — Clears the Recursion Desired flag.
- `dig google.com +noall +answer` — Displays only the answer section.

## 3. Wireshark Display Filters

- `dns` — Displays DNS packets.
- `dns && udp.port == 55002` — Isolates controlled DNS traffic.
- `dns.flags.response == 0` — Displays DNS queries.
- `dns.flags.response == 1` — Displays DNS responses.
- `dns.qry.name == "google.com"` — Displays DNS traffic involving the queried domain.
- `dns.qry.type == 1` — Displays A record queries and corresponding responses.
- `dns.qry.type == 28` — Displays AAAA record queries and responses.
- `dns.qry.type == 15` — Displays MX record queries and responses.
- `dns.qry.type == 2` — Displays NS record queries and responses.
- `dns.flags.rcode == 0` — Matches the NOERROR response-code value.
- `dns.flags.rcode == 3` — Displays NXDOMAIN responses.
- `dns.id == 0x97fe` — Isolates packets associated with the observed A query transaction identifier.
- `dns.resp.ttl` — Displays packets containing DNS resource record TTL fields.
- `dns.time` — Matches DNS responses with calculated response times.

The primary filter used was `dns && udp.port == 55002`. Other filters are included for reference.

## 4. Evidence Verification

Run from the project root:

```bash
capinfos 03-protocol-analysis/dns/captures/dns-communication.pcapng
```

Displays capture metadata, packet count, capture duration, file size and cryptographic hashes.

```bash
sha256sum 03-protocol-analysis/dns/captures/dns-communication.pcapng
```

Generates a SHA-256 evidence fingerprint.

## 5. TShark Packet Analysis

```bash
tshark -r 03-protocol-analysis/dns/captures/dns-communication.pcapng -Y dns -T fields -E header=y -e frame.number -e dns.id -e dns.flags.response -e dns.qry.name -e dns.qry.type -e dns.flags.rcode -e dns.count.answers -e dns.resp.ttl -e dns.time
```

Extracts structured DNS fields from the saved packet capture.

### Extracted Fields

- `frame.number` — Packet number.
- `dns.id` — DNS transaction identifier.
- `dns.flags.response` — Query or response indicator.
- `dns.qry.name` — Queried domain name.
- `dns.qry.type` — DNS record type.
- `dns.flags.rcode` — DNS response code.
- `dns.count.answers` — Number of answer records.
- `dns.resp.ttl` — Resource record TTL values.
- `dns.time` — DNS request-response interval in seconds.

## 6. Offline Analysis

```bash
wireshark 03-protocol-analysis/dns/captures/dns-communication.pcapng &
```

Reopens the saved DNS capture.

---

**Module:** 03.3 — DNS Analysis
