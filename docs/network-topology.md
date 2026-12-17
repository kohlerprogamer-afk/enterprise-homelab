# Network Topology

## Current Infrastructure

```mermaid
graph TD
    A[AT&T Home Gateway] -->|Wi-Fi| B[Dell Server]
    B -->|Ethernet| C[Cisco LAB-SW1]
    B --> D[Docker]
    D --> E[Uptime Kuma]
    E -.->|Ping Monitoring| C
    C --> F[VLAN 10 - Management]
    C --> G[VLAN 20 - Servers]
    C --> H[VLAN 30 - Clients]
    C --> I[VLAN 40 - Cyberlab]
    C -.-> J[Cisco Router - Planned]
    D -.-> K[Pi-hole - Planned]
```

## Current Capabilities

- Network segmentation using VLANs
- Static IP addressing
- Continuous infrastructure monitoring
- Docker container hosting

## Planned Improvements

- Router integration
- Inter-VLAN routing
- Network access controls
- Household DNS filtering
- Secure remote management

## Diagram Legend

- Solid connections represent existing infrastructure.
- Dashed connections represent monitoring or planned integration.

This diagram will be updated as the homelab develops.
