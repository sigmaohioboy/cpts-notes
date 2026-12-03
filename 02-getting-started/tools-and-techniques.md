# Getting Started - Tools & Techniques

## 1. Basic Pentesting Tools

A few tools that come up regularly during penetration testing:

| Tool | Purpose |
|---|---|
| Nmap | Network scanning and service enumeration |
| Netcat | Connecting to ports, listening for connections, and transferring data |
| Gobuster | Discovering directories and files on web servers |
| Burp Suite | Intercepting and analysing web traffic |
| SearchSploit | Searching Exploit-DB for public exploits |
| Metasploit | Exploitation framework |
| cURL | Making HTTP requests from the command line |

The tool you use depends on what you're trying to find out. One tool rarely gives you the full picture.

## 2. Service Scanning with Nmap

Nmap is used to discover hosts, identify open ports, and gather information about services running on a target.

### Basic scan

```bash
nmap <TARGET_IP>
```

Scans the most common 1,000 TCP ports.

### Scan all TCP ports

```bash
nmap -p- <TARGET_IP>
```

Checks all 65,535 TCP ports.

### Service and version detection

```bash
nmap -sV <TARGET_IP>
```

Attempts to identify the services and versions running on open ports.

### Default scripts and version detection

```bash
nmap -sC -sV <TARGET_IP>
```

Runs Nmap's default scripts alongside version detection.

### Scan specific ports

```bash
nmap -p 22,80,443 <TARGET_IP>
```

Useful when you already know which ports you want to investigate.

### Save scan results

```bash
nmap -sC -sV -oN scan.txt <TARGET_IP>
```

Saves the output in normal text format.

**Things to remember:**

- An open port means a service is accepting connections.
- A closed port is reachable but has no service listening.
- A filtered port means Nmap cannot determine its state because filtering is interfering with the scan.
- An open port is a starting point for enumeration, not automatically a vulnerability.

## 3. Web Enumeration

When a target has a web server, the next step is to understand what is running and what information is exposed.

### Check HTTP response headers

```bash
curl -I http://<TARGET_IP>
```

Displays the response headers without downloading the full page.

### Get the full response

```bash
curl -i http://<TARGET_IP>
```

Displays both the response headers and body.

### Directory and file discovery

Gobuster can be used to discover directories and files that aren't immediately visible on a website.

```bash
gobuster dir -u http://<TARGET_IP> -w <WORDLIST>
```

Useful when looking for login pages, admin panels, hidden directories, and other web resources.

### Check a specific path

```bash
curl -i http://<TARGET_IP>/<PATH>
```

Useful for investigating discovered directories or files.

**Things to look for:**

- Login pages and admin panels.
- Hidden directories and files.
- Exposed configuration or backup files.
- Application technologies and version information.
- Interesting HTTP response codes and headers.

## 4. Public Exploit Research

Finding a service version doesn't automatically mean it can be exploited. The next step is to research whether known vulnerabilities affect that version.

### Search using SearchSploit

```bash
searchsploit <SERVICE_NAME> <VERSION>
```

Example:

```bash
searchsploit vsftpd 2.3.4
```

### View exploit details

```bash
searchsploit -x <EXPLOIT_ID>
```

### Show the exploit file path

```bash
searchsploit -p <EXPLOIT_ID>
```

SearchSploit searches a local copy of Exploit-DB.

**Before using a public exploit:**

- Confirm the service version.
- Check whether the vulnerability applies to the target.
- Read the exploit code and understand its requirements.
- Check whether authentication or specific configurations are required.
- Use exploits carefully, especially outside lab environments.

A matching search result is a lead, not proof that the target is vulnerable.

## 5. Types of Shells

A shell provides command-line access to a system. During exploitation, shells are commonly used to interact with a compromised target.

### Bind Shell

The target opens a listening port, and the attacker connects to it.

```text
Attacker  ───────>  Target
                     Listening port
```

### Reverse Shell

The target initiates a connection back to the attacker's machine.

```text
Target  ───────>  Attacker
                  Listening port
```

A reverse shell is often useful when the target is behind a firewall or cannot accept incoming connections.

### Netcat Listener

On the machine receiving the reverse shell:

```bash
nc -lvnp 4444
```

The listener waits for an incoming connection on port 4444.

### Shell Stabilisation

A basic reverse shell may have limited functionality. For example, commands such as `clear`, interactive programs, and keyboard shortcuts may not work properly.

If Python is available on the target:

```bash
python3 -c 'import pty; pty.spawn("/bin/bash")'
```

This spawns a Bash shell through a pseudo-terminal.

It improves interaction, although additional terminal configuration may still be needed.

## 6. Privilege Escalation

After gaining initial access, the next step is to determine what permissions the compromised user has and whether higher privileges can be obtained.

On Linux, enumeration should cover:

- Current user and groups.
- Sudo permissions.
- SUID binaries.
- Writable files and directories.
- Running processes.
- Scheduled tasks and cron jobs.
- Installed software and potentially vulnerable services.

### Check the current user

```bash
whoami
```

```bash
id
```

### Check sudo permissions

```bash
sudo -l
```

Shows commands the current user is allowed to execute through sudo.

### Find SUID files

```bash
find / -perm -4000 -type f 2>/dev/null
```

Lists files with the SUID permission bit set.

SUID programs execute with the permissions of their file owner, which can sometimes introduce privilege escalation opportunities.

### Check system information

```bash
uname -a
```

Displays kernel and system information.

**Important:** Finding an unusual permission or binary doesn't automatically mean there's a vulnerability. Investigate how it works and whether it actually provides a path to higher privileges.

## 7. File Transfers

During an assessment, files may need to be transferred between the attacker machine and the target.

Netcat can be used for simple transfers when connectivity allows.

### Receive a file

On the receiving machine:

```bash
nc -lvnp 1234 > received.txt
```

### Send a file

On the machine containing the file:

```bash
nc <RECEIVER_IP> 1234 < file.txt
```

The receiver IP must be reachable from the sending machine.

Other options include HTTP servers, SCP, and Python's built-in HTTP server, depending on the environment.

## 8. General Workflow

The techniques above fit into a typical assessment workflow:

1. Identify the target and confirm connectivity.
2. Scan for open ports and services.
3. Enumerate the discovered services.
4. Research possible vulnerabilities.
5. Validate and exploit applicable weaknesses.
6. Obtain initial access.
7. Enumerate the compromised system.
8. Investigate privilege escalation opportunities.
9. Document findings and evidence.

The order can change depending on what is discovered. Enumeration is usually repeated throughout the assessment as new information becomes available.
