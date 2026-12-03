# Getting Started - Fundamentals

## 1. Information Security Overview

Information security is about protecting systems, networks, applications, and data from unauthorized access, misuse, or damage.

In penetration testing, the goal is to look at these systems from an attacker's perspective, identify weaknesses, and determine what could happen if those weaknesses were exploited.

A few areas of information security:

- **Offensive Security:** Finding and exploiting security weaknesses to understand how systems can be compromised.
- **Defensive Security:** Protecting systems, monitoring activity, and responding to security incidents.
- **Application Security:** Identifying and fixing vulnerabilities in software and web applications.
- **Network Security:** Protecting network infrastructure, devices, and communications.

Penetration testing falls under offensive security, but the findings are used to help improve security.

## 2. Getting a Pentesting Environment Ready

A penetration testing distribution comes with many of the tools needed for security assessments.

**Kali Linux** and **Parrot OS** are two popular choices. Both provide tools for reconnaissance, scanning, exploitation, password attacks, and other security tasks.

A typical setup includes:

- A Linux-based pentesting distribution.
- A terminal for running commands.
- Tools such as Nmap, Netcat, Gobuster, and Metasploit.
- A VPN connection for accessing lab environments.
- A place to store notes, scan results, and collected evidence.

The tools are only part of the setup. Having a working environment and keeping it organised makes practical work much easier.

## 3. Staying Organized

It's easy to lose track of things during an assessment, especially when working with multiple targets and tools.

Keep useful information as you go:

- Target IP addresses and hostnames.
- Open ports and discovered services.
- Commands used during enumeration.
- Interesting files, directories, and findings.
- Credentials or other useful information discovered during an authorised assessment.
- Potential vulnerabilities and their evidence.

It's also a good idea to save scan results instead of relying entirely on terminal history.

Good notes make it easier to retrace your steps, avoid repeating work, and write a proper report later.

## 4. Connecting Through a VPN

HTB uses VPN connections to give users access to machines in its lab environment.

After downloading the VPN configuration file, a connection can be established using OpenVPN:

```bash
sudo openvpn filename.ovpn
```

Once connected, the VPN assigns a tunnel interface and an IP address that can communicate with the lab network.

Useful commands for checking the connection:

```bash
ip a
```

```bash
ip route
```

`ip a` displays network interfaces and their assigned addresses, while `ip route` shows the routing table.

A successful VPN connection does not necessarily mean the target is reachable. Always check connectivity before starting an assessment.

## 5. Common Pentesting Terms

Some terms come up repeatedly when working through penetration testing exercises.

| Term | Meaning |
|---|---|
| Reconnaissance | Gathering information about a target. |
| Enumeration | Identifying services, users, directories, and other available information. |
| Exploitation | Taking advantage of a vulnerability. |
| Initial Foothold | Obtaining the first level of access to a target. |
| Privilege Escalation | Gaining higher permissions than the current user has. |
| Payload | Code or data delivered to perform a particular action. |
| Shell | An interface that allows interaction with a system. |
| Bind Shell | A shell where the target listens for an incoming connection. |
| Reverse Shell | A shell where the target connects back to the attacker's machine. |
| Proof of Concept (PoC) | A demonstration that a vulnerability can be exploited. |

Understanding these terms makes it easier to follow technical documentation and understand what is happening during an assessment.

## 6. Getting Started with Hack The Box

Hack The Box provides a platform for practising penetration testing in controlled environments.

There are two main platforms worth distinguishing:

- **HTB Academy:** Structured learning modules that teach concepts and techniques through explanations and interactive exercises.
- **HTB Labs:** Hands-on environments where you practise attacking machines and applying what you've learned.

When starting out, it's important to understand how the platform works, how to access machines, and how to use the available learning resources.

The Academy exercises are useful for learning individual techniques, while the machines help bring several techniques together into a complete attack.

## 7. Problem Solving

Not everything works the first time during a penetration test. Commands fail, exploits don't behave as expected, and sometimes the problem is simply a misunderstanding of the target.

A few things worth checking when stuck:

- Confirm that the target IP address is correct.
- Check whether the VPN connection is still active.
- Review command syntax and options.
- Verify service versions before trying an exploit.
- Read error messages instead of immediately trying another command.
- Check whether the technique actually applies to the target.

### Getting Help

Searching for help is part of the learning process.

Useful places to look include:

- Official tool documentation.
- Man pages (`man nmap`, for example).
- Hack The Box forums and community discussions.
- GitHub repositories and technical write-ups.
- Exploit-DB and vendor advisories.

The important thing is to understand why a solution works rather than simply copying commands from a walkthrough.

## 8. What's Next?

Completing the introductory material is only the beginning. The next step is to keep practising and gradually work towards solving machines without relying on walkthroughs.

Some useful habits:

- Revisit techniques and reproduce commands without looking at the solution.
- Practise enumeration before jumping into exploitation.
- Read documentation when using unfamiliar tools.
- Keep a record of what works and what doesn't.
- Work on machines that gradually increase in difficulty.

The aim is to become comfortable approaching unfamiliar systems, figuring out where to look, and working through problems independently.
