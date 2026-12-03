# Nmap Fundamentals

## 1. Enumeration

Enumeration is the process of collecting as much information as possible about a target.

The goal isn't just to find open ports. It's to understand what is running, how the services behave, and what information they expose.

Things to look for:
- Open ports and running services
- Service and software versions
- Information exposed by services
- Operating system details
- Misconfigurations and possible attack vectors

**Manual enumeration matters.** Tools like Nmap help speed things up, but they don't always reveal everything. Interacting directly with a service can expose information that an automated scan misses.

The important part is understanding the service, not just running more tools.

## 2. Introduction to Nmap

Nmap (Network Mapper) is an open-source tool used for network discovery and security auditing.

It can help identify:
- Live hosts on a network
- Open, closed and filtered ports
- Running services and their versions
- Operating systems
- Firewall and IDS/IPS behaviour

### Basic syntax

```bash
nmap <scan type> <options> <target>
```

Example:

```bash
sudo nmap -sS 10.10.10.10
```

### Main scanning techniques

| Option | Scan |
|---|---|
| `-sS` | TCP SYN scan |
| `-sT` | TCP Connect scan |
| `-sU` | UDP scan |
| `-sA` | TCP ACK scan |
| `-sN` | TCP Null scan |
| `-sF` | TCP FIN scan |
| `-sX` | TCP Xmas scan |
| `-sM` | TCP Maimon scan |
| `-sI` | Idle scan |
| `-sO` | IP protocol scan |

### SYN scan (`-sS`)

A SYN scan is also called a half-open scan because it doesn't complete the TCP three-way handshake.

Basic process:

1. Nmap sends a SYN packet.
2. A SYN-ACK response usually means the port is open.
3. An RST response means the port is closed.
4. No response, or certain error responses, can indicate a filtered port.

It is commonly used because it is fast and doesn't establish a full TCP connection.

### Connect scan (`-sT`)

A Connect scan completes the TCP three-way handshake.

It is useful when raw packet scanning isn't available, but it is generally easier to detect because it establishes a full connection.

## 3. Understanding Port States

Nmap can return six different port states.

| State | Meaning |
|---|---|
| `open` | A service is accepting connections or packets on the port. |
| `closed` | The port is reachable, but no service is listening. |
| `filtered` | Nmap cannot determine whether the port is open or closed because traffic is being filtered. |
| `unfiltered` | The port is reachable, but Nmap cannot determine whether it is open or closed. Usually seen with ACK scans. |
| `open|filtered` | Nmap cannot distinguish between an open port and a filtered port. |
| `closed|filtered` | Nmap cannot distinguish between a closed port and a filtered port. Seen with Idle scans. |

A port marked `filtered` isn't necessarily closed. A firewall may be dropping or rejecting the packets.

## 4. TCP and UDP Scanning

### TCP

TCP uses a connection-oriented process. The three-way handshake is:

```text
Client              Server
  | ---- SYN -------> |
  | <--- SYN-ACK ---- |
  | ---- ACK -------> |
```

Nmap uses the responses to determine the state of TCP ports.

### UDP

UDP is connectionless and doesn't use a three-way handshake.

This makes UDP scanning less straightforward:
- A UDP response usually indicates that the port is open.
- An ICMP port unreachable response indicates that the port is closed.
- No response may mean the port is open or filtered.

UDP scans can take longer because services often don't respond to unexpected packets.

## 5. Choosing Ports to Scan

Nmap scans the top 1,000 TCP ports by default.

You can narrow or expand the scan depending on what you're looking for.

| Option | Purpose |
|---|---|
| `-p 22,80,443` | Scan specific ports |
| `-p 1-1000` | Scan a port range |
| `-p-` | Scan all 65,535 TCP ports |
| `--top-ports 10` | Scan the 10 most common ports |
| `-F` | Fast scan of the top 100 ports |

A quick scan is useful for initial discovery, but it doesn't replace a full port scan when the situation calls for one.

## 6. Useful Options

| Option | Purpose |
|---|---|
| `-Pn` | Skip host discovery and treat the target as online |
| `-n` | Disable DNS resolution |
| `-v` | Increase output verbosity |
| `-vv` | Increase verbosity further |
| `--reason` | Show why Nmap assigned a particular port state |
| `--packet-trace` | Display packets sent and received |
| `--disable-arp-ping` | Disable ARP ping |

Example:

```bash
sudo nmap -sS -Pn -n --reason -p 22,80,443 10.10.10.10
```

This performs a SYN scan against the specified ports without host discovery or DNS resolution, and displays the reason for each port state.

---

## Key Takeaways

- Enumeration is about understanding the target, not just finding open ports.
- Nmap helps with host discovery, port scanning, service detection and OS detection.
- A port's state tells us what Nmap could determine from its probes.
- `filtered` does not mean closed.
- TCP and UDP behave differently, so their scan results must be interpreted differently.
- Manual interaction with services is still important.
