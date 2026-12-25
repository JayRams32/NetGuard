# NetGuard Project Requirements and Delivery Status

## Project
**NetGuard — Enterprise Network and Security Lab**

**Client scenario:** NexaTech Solutions (fictional)

## Objective
Design, configure and document a segmented multi-site enterprise network, with a separate remote-access VPN lab. Cloud integration and centralised monitoring remain future extensions.

## Requirements and Status

| Requirement | Status | Evidence / Notes |
|---|---|---|
| Model two office locations | Implemented in Packet Tracer | Pretoria HQ and Johannesburg branch |
| IPv4 addressing and subnetting | Documented | See [IP addressing plan](../network-design/ip-addressing.md) |
| Departmental VLAN design | Implemented in Packet Tracer | VLANs 10, 20, 30, 40 and 99; server VLAN 50 at HQ |
| Inter-VLAN routing | Implemented in Packet Tracer | Router-on-a-stick configuration |
| DHCP | Implemented in Packet Tracer | DHCP configuration in the simulated network |
| Routed connectivity between offices | Implemented in Packet Tracer | Routed WAN connectivity; not represented as an encrypted VPN |
| Remote-access VPN | Implemented separately | WireGuard on Ubuntu Server, interface wg0, UDP 51820 |
| Host firewall | Implemented | UFW rules documented in the lab notes |
| Packet capture and analysis | Evidence collected | Wireshark PCAPNG files and analysis document |
| Encrypted site-to-site VPN | Not implemented | Do not describe the Packet Tracer WAN as an encrypted tunnel |
| Azure virtual network integration | Planned | Address space reserved in the IP plan; no deployment claimed |
| Centralised monitoring and alerting | Planned | Not implemented |
| IT support / incident-management platform | Planned | Not implemented |
| Further security-policy testing | Planned | Add only when tests and results are recorded |

## Security Objectives
- Separate departments using VLANs.
- Limit administrative access to authorised management paths.
- Protect remote access with WireGuard authentication and encryption.
- Capture and inspect network traffic for troubleshooting and security learning.
- Keep configuration and test evidence with the project.

These are design objectives. Do not claim a control is enforced unless its configuration and test evidence are present.

## Technology Actually Used
- Cisco Packet Tracer
- Ubuntu Server
- WireGuard
- UFW
- Wireshark
- Git and GitHub

## Planned Technology
Azure networking, monitoring/alerting and an IT support application are future extensions, not part of the completed implementation.

## Deliverables
- Network topology and simulation
- IP addressing plan
- VLAN and routing configuration
- WireGuard remote-access VPN lab
- Firewall configuration evidence
- Wireshark packet captures and analysis
- Testing record
- Technical documentation
