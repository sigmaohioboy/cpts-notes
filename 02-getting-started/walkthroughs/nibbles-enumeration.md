# Nibbles - Enumeration

## Overview

The first stage of the Nibbles machine involved identifying the services exposed by the target and investigating the available web application.

The goal was to gather enough information to understand what was running and identify possible entry points before attempting exploitation.

## 1. Initial Scanning

Nmap was used to scan the target and identify exposed ports and services.

Typical commands used during this stage:

```bash
nmap -sC -sV <TARGET_IP>
```

For a more thorough TCP port scan:

```bash
nmap -p- <TARGET_IP>
```

The initial scan output was not saved, so the exact port numbers, service versions, and scan results are not reproduced here.

## 2. Identifying the Web Application

One of the services discovered on the target was a web server.

The website became the main focus of further enumeration. Instead of immediately attempting exploitation, the application was inspected to understand what it exposed and whether there were any interesting pages or functionality.

This led to the next stage: **Nibbles - Web Footprinting**.

## 3. Key Takeaways

- Start with port and service enumeration before attempting exploitation.
- Don't limit enumeration to identifying open ports; investigate the services running on them.
- A web server can expose useful information that isn't visible from an Nmap scan alone.
- Keep scan results saved during an assessment. They are useful when revisiting findings or preparing documentation.

**Note:** The original terminal output was not retained after completing the exercise. Exact scan results have therefore been omitted rather than reconstructed from memory.
