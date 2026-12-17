# Build Log 003: Cisco Router Recovery and Deployment

**Date:** December 17, 2026

## Objective

Restore a repurposed Cisco 2911 router to a clean configuration and integrate it into the homelab.

## Hardware

- Model: Cisco 2911 ISR G2
- Memory: 1 GB RAM
- Cisco IOS: 15.7(3)M6
- Hostname: LAB-R1

## Recovery Process

- Established serial console access using PuTTY.
- Accessed the ROMMON recovery environment.
- Bypassed and erased the previous startup configuration.
- Restored the configuration register to 0x2102.
- Identified an unexpected boot into an older IOS image.
- Configured the newer IOS image as the default.
- Successfully rebooted and verified the IOS version.

## Network Configuration

- Assigned a static management IP address.
- Established connectivity with LAB-SW1.
- Saved the router configuration.
- Added the router to Uptime Kuma.

## Connectivity Test

| Metric | Result |
|---|---|
| Ping requests | 20 |
| Successful responses | 20 |
| Packet loss | 0% |
| Average latency | 1 ms |

## Security Configuration

- Enabled SSH version 2.
- Generated 2048-bit RSA keys.
- Configured local administrator authentication.
- Disabled Telnet access.
- Restricted IPv4 SSH access to the management subnet.
- Successfully tested remote administration.

## Lessons Learned

- Cisco ROMMON recovery procedures.
- IOS boot image selection.
- Configuration register management.
- Network connectivity verification.
- Secure remote administration.

## Remaining Work

- VLAN trunking
- Inter-VLAN routing
- Network isolation testing
- Pi-hole deployment

## Status

Router operational and continuously monitored.

**Additional project spending: $0.**
