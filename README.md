# Homelab DNS Security Gateway #
Built a home DNS security gateway using a Raspberry Pi, Pi-hole, Hagezi blocklists, and Unbound behind a TP-Link router and an Xfinity gateway in bridge mode.

## Overview
This project replaced ISP-managed DNS behavior with a self-hosted DNS stack designed for visibility, privacy, and basic network security.

Final DNS flow:

```
Client devices
  ↓
TP-Link router DHCP
  ↓
Pi-hole on Raspberry Pi (192.168.0.2)
  ↓
Unbound on localhost (127.0.0.1:5335)
  ↓
Internet
```
The router remained the DHCP server, while Pi-hole handled DNS filtering for the network. Pi-hole DHCP was intentionally left disabled to keep the setup simple and stable.

Goals
Practice networking fundamentals such as bridge mode, DHCP, static IP addressing, and DNS routing

Build a network-wide filtering layer instead of relying only on browser extensions

Learn how a local recursive resolver works by integrating Unbound with Pi-hole

Create a portfolio project that demonstrates troubleshooting, Linux administration, and security-minded service design

## Lab Environment ##

  **Hardware**

Raspberry Pi

TP-Link AX1800 Wi-Fi 6 router

Xfinity gateway in bridge mode

Network details
Router / gateway: 192.168.0.1

Raspberry Pi static IP: 192.168.0.2

Pi-hole admin: http://192.168.0.2/admin

Unbound listener: 127.0.0.1:5335

## Architecture ##
```
Internet
  ↓
Xfinity gateway (bridge mode)
  ↓
TP-Link router
  ├─ Gateway: 192.168.0.1
  ├─ DHCP enabled
  └─ Primary DNS: 192.168.0.2
  ↓
Raspberry Pi
  ├─ Pi-hole
  └─ Unbound
  ↓
LAN clients
```
## What I Implemented ##
1. Network redesign
Put the Xfinity gateway into bridge mode

Made the TP-Link router the primary router for the network

Kept DHCP enabled on the TP-Link router

Confirmed the TP-Link router was issuing addresses in the 192.168.0.x subnet

2. Raspberry Pi DNS appliance
Set up the Raspberry Pi as a dedicated DNS and security appliance

Assigned it a static IP address of 192.168.0.2

Verified that the Pi-hole admin interface was reachable on the LAN

3. Pi-hole deployment
Installed Pi-hole on the Raspberry Pi

Configured the TP-Link router's DHCP settings so Primary DNS points to 192.168.0.2

Left Pi-hole DHCP disabled because the router was already serving DHCP reliably

Confirmed that client devices were sending live queries to Pi-hole

4. Blocklist hardening
Added the Hagezi Pro blocklist to extend filtering beyond Pi-hole defaults

Ran Gravity update to ingest the new domains

Observed active blocking on common trackers and telemetry domains

5. Unbound recursive resolver
Installed Unbound on the Raspberry Pi

Created a dedicated Pi-hole/Unbound config file

Configured Unbound to listen on 127.0.0.1 port 5335

Added the required root hints file

Validated the configuration with unbound-checkconf

Confirmed the service was running with systemctl status unbound.service

6. Pi-hole to Unbound integration
Changed Pi-hole upstream DNS from public resolvers to 127.0.0.1#5335

Verified local recursive resolution with dig

Confirmed successful replies were coming from 127.0.0.1#5335

## Validation ##
The build was validated with the following checks:

TP-Link DHCP settings showed Primary DNS = 192.168.0.2

Pi-hole dashboard showed active clients, blocked domains, and live query activity

unbound-checkconf completed successfully

systemctl status unbound.service showed the resolver as active and running

dig @127.0.0.1 -p 5335 google.com returned a successful answer from 127.0.0.1#5335

## Troubleshooting Highlights ##


This project involved real troubleshooting rather than only following an install guide.

## Issues worked through ##

Confirmed that Pi-hole DHCP should remain off because the router was already handling DHCP

Verified that YouTube ads were not a reliable success metric for Pi-hole, since YouTube serves ads from the same domains as content

Diagnosed why Unbound initially failed to start

Identified that the root.hints file was missing

Fixed the missing file and revalidated the resolver stack

## Skills Demonstrated ##

Home networking: bridge mode, DHCP, gateway and DNS configuration

Linux administration: package installation, service management, config editing, command-line validation

DNS operations: recursive resolution, local upstream design, validation with dig

Security tooling: Pi-hole deployment, blocklist management, DNS filtering visibility

Troubleshooting: debugging service startup failures and fixing configuration dependencies

## Why This Project Matters ##
This lab demonstrates how a layered DNS security stack can be designed and validated on a small home network.

Instead of sending DNS traffic directly to public resolvers, the network now uses:

Pi-hole for filtering, logging, and policy enforcement

Unbound for local recursive resolution and caching

That creates a cleaner architecture for privacy, visibility, and hands-on operational learning.
