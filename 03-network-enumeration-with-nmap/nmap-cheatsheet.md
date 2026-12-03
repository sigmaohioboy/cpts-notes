# Nmap Cheatsheet

## Basic syntax

```bash
nmap <options> <target>
```

## Host discovery

```bash
nmap -sn 10.10.10.0/24       # Discover live hosts
nmap -Pn 10.10.10.10         # Skip host discovery; scan anyway
nmap -n 10.10.10.10          # Disable DNS resolution
```

## Port scanning

```bash
nmap 10.10.10.10             # Default scan (top 1000 TCP ports)
nmap -p 22,80,443 10.10.10.10
nmap -p 1-1000 10.10.10.10
nmap -p- 10.10.10.10         # All TCP ports
nmap -F 10.10.10.10          # Fast scan (top 100 ports)
nmap --top-ports 10 10.10.10.10
```

### Scan types

```bash
-sS    # TCP SYN scan
-sT    # TCP Connect scan
-sU    # UDP scan
-sA    # TCP ACK scan
-sN    # TCP Null scan
-sF    # TCP FIN scan
-sX    # TCP Xmas scan
```

- `-sS`: Common TCP scan; doesn't complete the handshake.
- `-sT`: Completes the TCP handshake.
- `-sU`: Scans UDP ports.
- `-sA`: Useful for checking firewall filtering; doesn't identify open ports directly.

## Service and OS detection

```bash
nmap -sV 10.10.10.10         # Detect service versions
nmap -O 10.10.10.10          # OS detection
nmap -A 10.10.10.10          # Aggressive scan
```

## Nmap Scripting Engine (NSE)

```bash
nmap -sC 10.10.10.10                 # Default scripts
nmap --script <script> 10.10.10.10   # Run a specific script
nmap --script vuln 10.10.10.10       # Run vulnerability scripts
```

## Saving results

```bash
nmap -oN scan.txt 10.10.10.10   # Normal output
nmap -oG scan.gnmap 10.10.10.10 # Grepable output
nmap -oX scan.xml 10.10.10.10   # XML output
nmap -oA scan 10.10.10.10       # Save in all major formats
```

## Timing and performance

```bash
-T0 to -T5              # Scan timing (slowest to fastest)
--max-retries 2         # Limit probe retries
--min-rate 100          # Minimum packets sent per second
```

Faster scans can be noisier and may miss results on unstable networks.

## Firewall and packet inspection

```bash
--packet-trace           # Show sent and received packets
--reason                 # Show why Nmap assigned a port state
--source-port 53         # Use source port 53
-D RND:5                 # Use five random decoy addresses
-S <IP>                  # Set source IP
-e tun0                  # Use a specific network interface
```

## Useful combinations

```bash
# Full TCP port scan
sudo nmap -sS -p- 10.10.10.10

# Service detection on discovered ports
sudo nmap -sV -p 22,80,443 10.10.10.10

# UDP scan
sudo nmap -sU 10.10.10.10

# Detailed scan
sudo nmap -sC -sV -O 10.10.10.10

# Scan without host discovery or DNS lookup
sudo nmap -Pn -n 10.10.10.10
```

**Remember:** A port marked `filtered` isn't necessarily closed. It means Nmap couldn't determine whether it's open or closed. Investigate further instead of ruling it out.
