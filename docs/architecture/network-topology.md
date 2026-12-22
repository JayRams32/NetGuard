# NetGuard Network Topology

## Headquarters

Router-HQ
    |
Core-Switch-HQ
    |
Access-Switch-HQ
    |
    +-- IT workstation
    +-- Finance workstation
    +-- HR workstation
    +-- Sales workstation
    +-- Server

## Branch Office

Router-JHB
    |
Switch-JHB
    |
    +-- IT workstation
    +-- Finance workstation
    +-- Sales workstation

## WAN

Router-HQ <---- WAN ----> Router-JHB

## Future Hybrid Cloud

Headquarters
    |
Firewall
    |
VPN
    |
Azure Virtual Network
    |
Cloud Resources

## Future Remote Access

Remote Employee
    |
WireGuard VPN
    |
Company Firewall
    |
Approved Company Resources
