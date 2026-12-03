
# Nibbles - Web Footprinting

## Overview

After identifying the web server during enumeration, the next step was to take a closer look at the website.

The idea was to find out what was running behind it, identify anything interesting, and see if there was an entry point worth investigating.

## 1. Inspecting the Website

I opened the target IP in a browser and started looking around the website.

Things worth checking during web footprinting:

- Page content and source code.
- Links and directories.
- Login pages and admin panels.
- Comments or information left in the HTML source.
- Technologies used by the application.

Not everything interesting will be visible on the homepage, so it's worth checking the source code and other discovered paths as well.

## 2. Directory and File Discovery

Directory enumeration helps uncover resources that aren't linked directly from the website.

Gobuster can be used for this:

```bash
gobuster dir -u http://<TARGET_IP> -w <WORDLIST>
```

Discovered paths should be investigated individually rather than assumed to be vulnerabilities.

## 3. Following Up on Discoveries

During this stage, the focus shifted from simply viewing the website to understanding the application and its exposed functionality.

The information gathered here helped identify the route used to obtain initial access in the next stage.

I haven't retained the original Gobuster output or every path discovered, so I'm leaving out exact results rather than guessing.

## Key Takeaways

- Don't stop at the homepage when investigating a web server.
- Check page source and discovered directories.
- Identify the technologies and applications running behind the website.
- Follow up on interesting discoveries before attempting exploitation.
- Keep useful paths and findings in your notes as you go.

The next stage was using the information gathered from the website to obtain an initial foothold on the machine.
