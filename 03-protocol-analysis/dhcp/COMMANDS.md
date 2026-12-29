# Module 03.4 — DHCP Command Reference

## 1. Network Configuration

- `ip -br a` — Displays network interfaces and assigned IP addresses.
- `ip route` — Displays the routing table and default gateway.
- `nmcli connection show --active` — Displays active network connections.
- `nmcli -f IP4,DHCP4 device show eth0` — Displays IPv4 configuration and DHCP-provided parameters for eth0.

## 2. DHCP Traffic Generation

```bash
sudo nmcli connection down "Wired connection 1"; sleep 2; sudo nmcli connection up "Wired connection 1"
```

Deactivates and reactivates the Ethernet connection to trigger network configuration through DHCP.

### Command Explanations

- `sudo` — Executes commands with administrator privileges.
- `nmcli connection down` — Deactivates the specified network connection.
- `sleep 2` — Pauses execution for two seconds.
- `nmcli connection up` — Reactivates the specified network connection.
- `Wired connection 1` — Identifies the configured Ethernet connection.

## 3. Wireshark Display Filters

- `dhcp` — Displays DHCP packets.
- `udp.port == 67` — Displays UDP traffic involving the DHCP server port.
- `udp.port == 68` — Displays UDP traffic involving the DHCP client port.
- `udp.port == 67 || udp.port == 68` — Displays DHCP-related UDP traffic.
- `dhcp || udp.port == 67 || udp.port == 68` — Displays DHCP packets and traffic involving the standard DHCP ports.
- `dhcp.option.dhcp == 1` — Displays DHCP Discover messages.
- `dhcp.option.dhcp == 2` — Displays DHCP Offer messages.
- `dhcp.option.dhcp == 3` — Displays DHCP Request messages.
- `dhcp.option.dhcp == 5` — Displays DHCP ACK messages.
- `dhcp.option.dhcp == 6` — Displays DHCP NAK messages.
- `dhcp.option.dhcp == 7` — Displays DHCP Release messages.
- `ip.dst == 255.255.255.255` — Displays IPv4 limited broadcast packets.
- `eth.dst == ff:ff:ff:ff:ff:ff` — Displays Ethernet broadcast frames.

The combined DHCP and UDP port filter was used during the investigation. Additional filters are provided for reference.

## 4. Evidence Verification

```bash
capinfos 03-protocol-analysis/dhcp/captures/dhcp-communication.pcapng
```

Displays capture metadata, packet count, duration, file size and cryptographic hashes.

```bash
sha256sum 03-protocol-analysis/dhcp/captures/dhcp-communication.pcapng
```

Generates a SHA-256 fingerprint for evidence integrity verification.

## 5. TShark Packet Analysis

```bash
tshark -r 03-protocol-analysis/dhcp/captures/dhcp-communication.pcapng -Y dhcp -V
```

Displays detailed DHCP packet headers and options.

### Arguments

- `-r` — Reads a saved packet capture.
- `-Y dhcp` — Applies the DHCP display filter.
- `-V` — Displays detailed protocol information.

The verbose output was used to analyse transaction IDs, DHCP message types, requested addresses, assigned addresses, lease duration, subnet masks, default gateways and DNS servers.

## 6. Offline Analysis

```bash
wireshark 03-protocol-analysis/dhcp/captures/dhcp-communication.pcapng &
```

Opens the saved DHCP capture for offline analysis.

---

**Module:** 03.4 — DHCP Analysis
