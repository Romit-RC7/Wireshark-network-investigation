# Module 03.1 — TCP Command Reference

## 1. Project Setup

- `mkdir -p 03-protocol-analysis/tcp/captures` — Creates the TCP packet capture directory.
- `mkdir -p 03-protocol-analysis/tcp/screenshots` — Creates the TCP screenshot directory.
- `touch README.md COMMANDS.md` — Creates documentation files in the current working directory if they do not exist.
- `tree 03-protocol-analysis/tcp` — Displays the TCP investigation directory structure.

## 2. Traffic Generation

- `wireshark &` — Launches Wireshark as a background process.
- `curl -4 --http1.1 --local-port 45000 https://google.com` — Generates IPv4 HTTPS traffic using local TCP port 45000.
- `curl -4 --http1.1 --local-port 55000 https://google.com` — Generates IPv4 HTTPS traffic using local TCP port 55000.

### cURL Arguments

- `curl` — Transfers data to or from a server.
- `-4` — Forces IPv4 communication.
- `--http1.1` — Uses HTTP/1.1 rather than newer HTTP versions.
- `--local-port` — Specifies the local port used for the connection.

## 3. TCP Display Filters

- `tcp` — Displays all TCP packets.
- `tcp.port == 443` — Displays TCP traffic involving port 443.
- `tcp.port == 45000` — Isolates traffic involving local port 45000.
- `tcp.port == 55000` — Isolates traffic involving local port 55000.
- `tcp.stream == 2` — Displays TCP stream 2 in the original first capture.

TCP stream indices are assigned by Wireshark and may differ between capture files.

## 4.
