# Network Topology

Last updated: December 17, 2026

## Overview

This homelab uses repurposed Cisco enterprise networking equipment to develop practical networking, cybersecurity, system administration, and infrastructure monitoring skills.

## Current Physical Topology

```
Cisco 2911 Router (LAB-R1)
192.168.10.1
        |
      Gi0/0
        |
     Gi1/0/2
        |
Cisco Switch (LAB-SW1)
192.168.10.2
        |
     Gi1/0/1
        |
Management Workstation
192.168.10.100
        |
Docker Desktop
        |
Uptime Kuma
```

## Management Network

| Device | Hostname | IP Address | Status |
|---|---|---|---|
| Cisco 2911 | LAB-R1 | 192.168.10.1 | Operational |
| Cisco Switch | LAB-SW1 | 192.168.10.2 | Operational |
| Dell Workstation | Management PC | 192.168.10.100 | Operational |

Subnet mask: 255.255.255.0

## VLAN Architecture

| VLAN | Name | Subnet | Switch Ports | Status |
|---|---|---|---|---|
| 10 | MANAGEMENT | 192.168.10.0/24 | 1–4 | Operational |
| 20 | SERVERS | 192.168.20.0/24 | 5–8 | Routing planned |
| 30 | CLIENTS | 192.168.30.0/24 | 9–16 | Routing planned |
| 40 | CYBERLAB | 192.168.40.0/24 | 17–20 | Routing planned |

VLANs have been created on the switch. Subnets for VLANs 20, 30, and 40 are planned but not yet configured for routing.

## Current Services

- SSH remote administration
- Docker Desktop
- Uptime Kuma
- ICMP availability monitoring
- Cisco Discovery Protocol

## Security Controls

- SSH version 2 enabled on both network devices.
- Local administrator authentication.
-
