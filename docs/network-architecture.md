# Network Architecture

## Overview

The homelab is designed to provide a segmented environment for networking, server administration and cybersecurity experimentation.

## VLAN Configuration

| VLAN ID | Name | Switch Ports |
|---|---|---|
| 10 | MANAGEMENT | 1–4 |
| 20 | SERVERS | 5–8 |
| 30 | CLIENTS | 9–16 |
| 40 | CYBERLAB | 17–20 |
| 1 | DEFAULT | 21–24 |

## Infrastructure

- Cisco enterprise switch: LAB-SW1
- Cisco enterprise router: Pending configuration
- Dell server: Docker and Uptime Kuma
- Raspberry Pi: Pending deployment

## Network Design Objectives

- Separate management, server and client traffic.
- Establish an isolated cybersecurity testing environment.
- Implement controlled communication between VLANs.
- Monitor infrastructure availability.
- Deploy centralized DNS filtering using Pi-hole.

## Current Status

VLANs have been configured on the switch. Management connectivity and network monitoring are operational.

Router configuration, inter-VLAN routing and security access controls are pending implementation and testing.
