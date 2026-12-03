# AERIS — Privacy-focused desktop VPN client

I started AERIS to use my own VPN server and control what it stores.
I wanted to know whether my traffic was actually going through the tunnel,
what happened if the connection dropped, and how to get back online safely.

## Desktop interface concept

![AERIS desktop concept showing VPN connection status and protection checks](./aeris-desktop-concept-en.png)

*Design concept with sample data, not a screenshot of the current build.*
## What I verified

| Environment | Result |
| --- | --- |
| **Linux Mint 22.1 · Hysteria2** | Installed a single `.deb`, configured and connected in the desktop app, and verified DNS and HTTPS through the VPN. Explicitly disconnecting restored ordinary internet access. Reopening the app showed the saved connection with the VPN off. |
| **Ubuntu 24.04.5 LTS · isolated lab** | Switched from Hysteria2 to VLESS/TCP/REALITY and back in the desktop app. Verified traffic through both tunnels and confirmed that direct connectivity returned after disconnecting. |
| **Ubuntu 24.04.5 LTS · forced-stop tests** | Stopped each VPN process separately. An independent observer on the lab network saw no new direct test traffic on the monitored channels, including IPv4, IPv6, and DNS. |

## Current status

AERIS is a Linux prototype. The disconnect and forced-stop results above
apply to the tested builds and environments. Broader network and Windows
validation, along with verification of server data retention, are pending.
The next Linux check is recovery from a failed connection attempt through
the desktop app.

This repository contains the public case study. The source code,
installers, and server access details are private.

*Updated December 3, 2026.*
