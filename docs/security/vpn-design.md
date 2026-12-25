# NetGuard Remote Access VPN Design
# NetGuard VPN Architecture

## 1. Overview

NetGuard uses WireGuard to provide secure remote access to an internal
network through an Ubuntu Server 24.04 LTS VPN gateway.

The VPN allows an authorised remote client to communicate with resources
on the simulated internal LAN.

## 2. Technologies

- Ubuntu Server 24.04 LTS
- WireGuard VPN
- UFW firewall
- Netplan network configuration
- VirtualBox
- macOS WireGuard client

## 3. Network Addressing

| Component | IP Address |
|---|---|
| VPN Gateway | 10.255.0.1 |
| Mac VPN Client | 10.255.0.2 |
| VPN Network | 10.255.0.0/24 |
| Internal LAN Gateway | 10.10.50.1 |
| Internal LAN Test Host | 10.10.50.10 |
| VirtualBox NAT Interface | 10.0.2.15 |
| VirtualBox Host-only Interface | 192.168.56.2 |

The internal LAN uses a Linux bridge named br-lan.

## 4. VPN Configuration

WireGuard runs on Ubuntu Server using UDP port 51820.

The server configuration includes:

- VPN interface: wg0
- VPN gateway address: 10.255.0.1/24
- Listening port: 51820
- IP forwarding enabled

The Mac client connects using the WireGuard application.

The client receives the VPN address 10.255.0.2/24.

## 5. Internal LAN Configuration

A Linux bridge named br-lan connects the internal LAN interface
(enp0s9) to the gateway.

The bridge has the address:

10.10.50.1/24

Netplan manages this configuration to ensure it persists after reboot.

A temporary Linux network namespace was used to simulate an internal
LAN device during testing.

## 6. Firewall and Security

UFW is enabled on the Ubuntu server.

The firewall is configured to:

- Allow WireGuard traffic on UDP port 51820.
- Allow authorised SSH management access.
- Allow VPN-to-LAN forwarding.
- Allow return traffic from the LAN to VPN clients.
- Deny unsolicited incoming traffic by default.
- Deny routed traffic unless explicitly permitted.

IP forwarding is enabled to support communication between wg0 and br-lan.

## 7. Testing and Verification

The following tests were successfully completed:

| Test | Result |
|---|---|
| WireGuard handshake | PASS |
| Mac to VPN gateway ping | PASS |
| LAN test host to gateway ping | PASS |
| VPN client to LAN test host ping | PASS |
| VPN client to LAN HTTP service | PASS |
| Netplan configuration validation | PASS |
| Network configuration after Netplan apply | PASS |
| HTTP access after Netplan apply | PASS |

The HTTP test used a temporary Python HTTP server on port 8080.

The temporary test host and HTTP server were removed after testing.

## 8. Current Limitations

The VirtualBox VPN environment and Cisco Packet Tracer enterprise
network are currently separate environments.

The successful VPN-to-LAN test demonstrates routed access to a
simulated internal LAN host.

It does not yet demonstrate an encrypted site-to-site VPN between
Pretoria HQ and Johannesburg.

Integration with the wider enterprise network is a future development
phase.

## 9. Future Improvements

- Integrate the VPN gateway with the wider NetGuard network.
- Implement site-to-site VPN connectivity.
- Introduce additional firewall policies.
- Configure network monitoring and logging.
- Deploy VPN infrastructure in Microsoft Azure.
- Document security testing and troubleshooting procedures.
## Objective
Provide secure remote access to NexaTech Solutions using WireGuard VPN.

## VPN Technology
WireGuard

## VPN Addressing
Network: 10.255.0.0/24
Server: 10.255.0.1
Client 1: 10.255.0.2
Client 2: 10.255.0.3
Client 3: 10.255.0.4

## VPN Configuration
Protocol: UDP
Port: 51820

## Security Requirements
- Encrypted VPN communication
- Public/private key authentication
- Restricted network access
- Firewall enforcement
- Connectivity testing
- VPN logging and monitoring

## Planned Testing
- VPN handshake verification
- Client connectivity
- Internal server access
- Access restriction testing
