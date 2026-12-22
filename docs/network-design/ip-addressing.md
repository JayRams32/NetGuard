# NetGuard IP Addressing Plan

## Organisation
NexaTech Solutions

## 1. Pretoria Headquarters

| Department | VLAN | Subnet | Gateway |
| IT | 10 | 10.10.10.0/24 | 10.10.10.1 |
| Finance | 20 | 10.10.20.0/24 | 10.10.20.1 |
| HR | 30 | 10.10.30.0/24 | 10.10.30.1 |
| Sales | 40 | 10.10.40.0/24 | 10.10.40.1 |
| Servers | 50 | 10.10.50.0/24 | 10.10.50.1 |
| Management | 99 | 10.10.99.0/24 | 10.10.99.1 |

## 2. Johannesburg Branch

| Department | VLAN | Subnet | Gateway |
| IT | 10 | 10.20.10.0/24 | 10.20.10.1 |
| Finance | 20 | 10.20.20.0/24 | 10.20.20.1 |
| HR | 30 | 10.20.30.0/24 | 10.20.30.1 |
| Sales | 40 | 10.20.40.0/24 | 10.20.40.1 |
| Management | 99 | 10.20.99.0/24 | 10.20.99.1 |

## 3. Cloud Infrastructure

- Azure VNet: 10.30.0.0/16
- Application subnet: 10.30.1.0/24
- Management subnet: 10.30.2.0/24

## 4. VPN

- VPN address pool: 10.255.0.0/24
- WAN transit: 172.16.0.0/30

## 5. Address Allocation

- .1: Default gateway
- .2-.49: Infrastructure and static devices
- .50-.200: DHCP client pool
- .201-.254: Reserved

## 6. Network Security

- Departmental network separation through VLANs.
- Firewall rules restrict interdepartmental communication.
- Remote access requires VPN authentication.
- Management networks are restricted to authorised IT personnel.
