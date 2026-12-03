# Nibbles - Initial Foothold

## Overview

After investigating the web application, the next objective was to find a way to gain access to the machine.

The goal at this stage was to move from having access to the website to getting a shell on the underlying system.

## 1. Getting Initial Access

The web application provided the attack surface for gaining access.

Rather than stopping at identifying the application, the next step was to investigate its weaknesses and determine whether they could be used to execute commands on the server.

The exploitation process eventually provided a way to execute commands remotely and establish a reverse shell.

## 2. Setting Up a Listener

Before triggering the reverse shell, I needed a listener on my attacking machine to receive the incoming connection.

```bash
nc -nlv 4444
```

This listens on port 4444 and waits for the target to connect back.

The IP address used in the reverse shell payload must be the attacking machine's reachable IP address. For HTB, this means using the VPN interface address, not necessarily the local Wi-Fi address.

## 3. Obtaining a Shell

Once the reverse shell was triggered, the target connected back to my listener.

I obtained a shell as:

```bash
whoami
```

```text
nibbler
```

This confirmed that initial access was successful.

## 4. Improving Shell Interaction

The initial reverse shell had limited functionality, so I used Python to spawn a Bash shell through a pseudo-terminal.

```bash
python3 -c 'import pty; pty.spawn("/bin/bash")'
```

I then checked the current user and explored the home directory.

```bash
whoami
cd /home/nibbler
ls
```

The directory contained:

```text
personal.zip
user.txt
```

The `personal.zip` archive became relevant during the privilege escalation stage.

## Key Takeaways

- Initial access is not the same as having administrative privileges.
- A reverse shell requires a listener on the attacking machine.
- Use the correct VPN interface address when establishing a callback.
- Stabilising a shell makes post-exploitation work easier.
- Always enumerate the system after obtaining access. There may be useful files and misconfigurations waiting to be discovered.
