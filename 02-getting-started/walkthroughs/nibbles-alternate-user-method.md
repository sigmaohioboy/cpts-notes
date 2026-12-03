# Nibbles - Alternate User Method (Metasploit)

## Overview

HTB also covers an alternative way of approaching the Nibbles machine using Metasploit.

The idea is to demonstrate that the same target can sometimes be approached using different tools and exploitation methods.

## 1. Metasploit

Metasploit is an exploitation framework used to research, configure, and execute exploits against vulnerable services and applications.

Start the framework with:

```bash
msfconsole
```

Search for a relevant module:

```bash
search <SERVICE_OR_VULNERABILITY>
```

Display information about a selected module:

```bash
info <MODULE>
```

## 2. Configuring an Exploit

Metasploit modules usually require options such as:

- `RHOSTS` – Target IP address.
- `RPORT` – Target port.
- `LHOST` – Attacking machine's callback IP.
- `LPORT` – Local port used for the callback.

Check the required options with:

```bash
show options
```

Set an option using:

```bash
set RHOSTS <TARGET_IP>
```

## 3. Running the Module

Once the required options are configured, the module can be executed with:

```bash
run
```

or:

```bash
exploit
```

The result depends on the selected module and whether the target meets its requirements.

## Key Takeaways

- Metasploit provides a structured way to work with known exploits.
- Always read the module information before running it.
- Understand the required options, especially target and callback addresses.
- A successful exploit does not remove the need to understand what happened behind the scenes.
- Being able to reproduce an attack manually is still important, even when a framework automates parts of the process.

**Note:** The exact Metasploit module, configuration, and output from this exercise were not retained, so this file covers the general workflow rather than claiming a specific exploit was executed.
