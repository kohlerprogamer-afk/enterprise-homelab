# Enterprise Networking & Cybersecurity Homelab

## Overview

I'm a high school student building a personal homelab to develop practical experience in networking, cybersecurity, system administration and server infrastructure.

This project began in December 2026 using repurposed enterprise equipment with an initial budget of $0.

## Hardware

- Cisco enterprise switch
- Cisco enterprise router
- Dell laptop
- Intel Core Ultra 7 155U
- 16 GB RAM
- 512 GB NVMe SSD

## Network Architecture

| VLAN | Purpose |
|---|---|
| 10 | Management |
| 20 | Servers |
| 30 | Clients |
| 40 | Cybersecurity Lab |

## Completed Projects

- [x] Physical equipment installation
- [x] Cisco switch connectivity
- [x] Static IP addressing
- [x] Docker installation
- [x] Uptime Kuma monitoring
- [x] Kali Linux virtual machine
- [x] Wireshark installation

## Upcoming Projects

- [ ] Cable management
- [ ] Cisco router configuration
- [ ] Inter-VLAN routing
- [ ] SSH management
- [ ] Pi-hole DNS filtering
- [ ] WireGuard VPN
- [ ] Centralized logging
- [ ] Security monitoring
- [ ] Network attached storage

## Project Goals

Build a reliable, secure and segmented network while gaining hands-on technical experience beyond the classroom.

## Total Investment

$0

## Status

Actively under development.

## December 17, 2026 | Network Management and SSH Security

### Completed
- Configured and verified SSH version 2 on the Cisco 2911 router and Cisco switch.
- Configured local administrator authentication.
- Restricted inbound IPv4 SSH access to the management subnet using standard access control lists.
- Disabled Telnet access on VTY lines.
- Successfully tested SSH connections from the management workstation.
- Verified physical network connectivity using Cisco Discovery Protocol (CDP).
- Saved router and switch configurations.

### Management Network

| Device | IP Address |
|---|---|
| LAB-R1 | 192.168.10.1 |
| LAB-SW1 | 192.168.10.2 |
| Management workstation | 192.168.10.100 |

### Next Steps
- Configure VLAN trunking.
- Implement inter-VLAN routing.
- Test network segmentation and access restrictions.
- Back up sanitized device configurations.
- Deploy additional network services.
