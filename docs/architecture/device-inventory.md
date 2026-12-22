# NetGuard Device Inventory

## Pretoria Headquarters

| Device | Model | Quantity | Purpose |
|---|---|---:|---|
| Router | Cisco 2911 | 1 | Routing |
| Switch | Cisco 2960 | 2 | VLAN connectivity |
| PC | Generic PC | 5 | Department workstations |
| Server | Generic Server | 1 | Internal services |

## Johannesburg Branch

| Device | Model | Quantity | Purpose |
|---|---|---:|---|
| Router | Cisco 2911 | 1 | Branch routing |
| Switch | Cisco 2960 | 1 | LAN connectivity |
| PC | Generic PC | 3 | Employee workstations |
| Server | Generic Server | 1 | Optional branch services |

## Planned Connectivity

- Pretoria router connects to Pretoria core switch.
- Core switch connects to access switch.
- Access switches connect to departmental PCs.
- Server connects to the headquarters network.
- Pretoria router connects to Johannesburg router over WAN.
- Johannesburg router connects to branch switch.

## Future Infrastructure

- pfSense firewall.
- WireGuard remote access VPN.
- Microsoft Azure Virtual Network.
- Azure Virtual Machines.
- NetGuard monitoring dashboard.
