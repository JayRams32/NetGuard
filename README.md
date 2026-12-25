# NetGuard

**Enterprise Network Infrastructure, Cloud and Security Lab**

NetGuard is a hands-on enterprise networking and security portfolio project built around a fictional organisation, NexaTech Solutions. It demonstrates how a multi-site business network can be designed, segmented, secured and tested using practical infrastructure tools.

## Lab Environment

The project models:
- Pretoria headquarters
- Johannesburg branch
- Remote VPN access
- A planned Microsoft Azure cloud environment

## Implemented

- IPv4 subnetting and addressing plans for both office locations.
- Departmental VLAN design and segmentation.
- Inter-VLAN routing and DHCP configuration in Cisco Packet Tracer.
- Routed connectivity between the simulated office networks.
- Ubuntu Server deployment for the WireGuard VPN.
- WireGuard remote-access VPN using the `wg0` interface and UDP port `51820`.
- UFW firewall rules to control server access and VPN traffic.
- Wireshark packet captures saved in PCAPNG format.
- Technical documentation for the network design, addressing plan and packet analysis.

## Technology

| Area | Tools |
|---|---|
| Network simulation | Cisco Packet Tracer |
| Server | Ubuntu Server |
| VPN | WireGuard |
| Firewall | UFW |
| Packet analysis | Wireshark |
| Version control | Git and GitHub |

## Planned Extensions

The following are project objectives, not yet represented as completed implementation:
- Microsoft Azure virtual network integration.
- Centralised network monitoring dashboard.
- Automated monitoring and alerting.
- IT support and incident-management functionality.
- Further firewall policy and security testing.
- A dedicated site-to-site VPN between office networks, if required by the final architecture.

## Important Architecture Note

The Packet Tracer environment demonstrates routed connectivity between the simulated office networks. The WireGuard implementation is a separate remote-access VPN lab hosted on Ubuntu Server. It should not be described as an encrypted site-to-site tunnel between the Packet Tracer offices.

## Repository Structure

- `docs/architecture/` — project requirements and architecture documentation.
- `docs/network-design/` — network addressing and design documentation.
- `docs/security/` — security and Wireshark analysis documentation.
- `evidence/` — practical lab evidence, including packet captures.

## Disclaimer

NetGuard uses a fictional organisation and an isolated lab environment for educational and portfolio purposes. Configurations and results should be validated in the lab before being used in a production network.


## Documentation

- [Project requirements and delivery status](docs/architecture/project-requirements.md)
- [Network architecture diagram](docs/architecture/network-architecture.md)
- [IP addressing plan](docs/network-design/ip-addressing.md)
- [WireGuard and Wireshark analysis](docs/security/wireshark-analysis.md)
- [Testing and validation record](docs/testing/testing-and-validation.md)

## Evidence

The `.pcapng` files in `evidence/screenshots/` are Wireshark packet captures. Open them in Wireshark; they are not image screenshots.
