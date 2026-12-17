# Homelab Build Log 002: Network Monitoring

## Objective

Evaluate network reliability using Uptime Kuma and identify potential connectivity issues during unattended operation.

## Monitoring Results

| Metric | Result |
|---|---|
| Monitored device | LAB-SW1 |
| Recorded uptime | 99.91% |
| Devices online | 1 |
| Devices offline | 0 |
| Recorded incidents | 1 |
| Time between failure and recovery notifications | 30 seconds |

## Incident Report

On December 15, 2026, Uptime Kuma detected a connectivity interruption at 11:23:30 PM. Connectivity was restored at 11:24:00 PM.

The underlying cause has not yet been determined.

## Lessons Learned

- Continuous monitoring helps identify connectivity interruptions during unattended operation.
- Failed ping requests do not necessarily indicate hardware failure.
- Historical monitoring data provides a baseline for future troubleshooting.

## Next Steps

- Investigate the recorded connectivity interruption.
- Improve physical cable management.
- Configure the Cisco router.
- Implement VLAN routing and network isolation.
- Deploy Pi-hole for DNS filtering.
- Expand infrastructure monitoring.

## Project Status

Operational and actively under development.

**Total project investment: $0.**
