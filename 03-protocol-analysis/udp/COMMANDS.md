# Module 03.2 — UDP Command Reference

## 1. Traffic Generation

- `dig -4 -b 192.168.0.14#55001 @8.8.8.8 google.com A +notcp` — Generates a DNS query using IPv4 and a specified UDP source port.

### Command Arguments

- `dig` — Performs DNS queries.
- `-4` — Forces IPv4 communication.
- `-b 192.168.0.14#55001` — Binds the query to the specified local IP address and source port.
- `@8.8.8.8` — Specifies the destination DNS server.
- `google.com` — Specifies the domain name being queried.
- `A` — Requests IPv4 address records.
- `+notcp` — Initiates the DNS query using UDP instead of TCP.

## 2. Wireshark Display Filters

- `udp` — Displays all UDP packets.
- `udp.port == 55001` — Isolates UDP traffic involving the controlled source port.
- `udp.port == 53` — Displays UDP traffic involving DNS port 53.
- `udp.srcport == 55001` — Displays UDP packets originating from port 55001.
- `udp.dstport == 55001` — Displays UDP packets destined for port 55001.
- `udp && ip.addr == 8.8.8.8` — Displays UDP traffic involving the specified DNS server.
- `udp.stream == 1` — Isolates UDP stream number 1 in the original capture. Stream indices are capture-specific.
- `udp.length` — Matches packets containing the UDP length field.

The primary display filter used during this investigation was `udp.port == 55001`. Other filters are included for future reference.

## 3. Capture Verification

Commands executed from the project root:

```bash
capinfos 03-protocol-analysis/udp/captures/udp-communication.pcapng
```

Displays capture metadata, packet count, capture duration, file size and integrity hashes.

```bash
sha256sum 03-protocol-analysis/udp/captures/udp-communication.pcapng
```

Generates a SHA-256 fingerprint for evidence integrity verification.

## 4. TShark Packet Analysis

```bash
tshark -r 03-protocol-analysis/udp/captures/udp-communication.pcapng -Y udp -T fields -E header=y -e frame.number -e ip.src -e ip.dst -e udp.srcport -e udp.dstport -e udp.length -e udp.checksum -e frame.len
```

Extracts structured UDP packet information from the saved PCAPNG file.

### TShark Arguments

- `-r` — Reads a saved packet capture.
- `-Y udp` — Applies the UDP display filter.
- `-T fields` — Outputs selected packet fields.
- `-E header=y` — Includes column headings.
- `-e frame.number` — Extracts packet numbers.
- `-e ip.src` — Extracts source IP addresses.
- `-e ip.dst` — Extracts destination IP addresses.
- `-e udp.srcport` — Extracts UDP source ports.
- `-e udp.dstport` — Extracts UDP destination ports.
- `-e udp.length` — Extracts UDP header and payload length.
- `-e udp.checksum` — Extracts UDP checksums.
- `-e frame.len` — Extracts complete captured frame lengths.

## 5. Offline Analysis

```bash
wireshark 03-protocol-analysis/udp/captures/udp-communication.pcapng &
```

Reopens the saved capture for offline investigation.

---

**Module:** 03.2 — UDP Analysis
