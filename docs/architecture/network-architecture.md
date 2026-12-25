# NetGuard Architecture

This diagram distinguishes the simulated enterprise network from the separately implemented VPN lab. It is a logical overview, not a live deployment diagram.

```mermaid
flowchart TB
    subgraph PT["Cisco Packet Tracer — simulated enterprise network"]
      HQ["Pretoria HQ\nDepartment VLANs\n10.10.x.0/24"]
      WAN["Routed WAN connectivity"]
      BR["Johannesburg Branch\nDepartment VLANs\n10.20.x.0/24"]
      HQ <--> WAN
      WAN <--> BR
    end

    subgraph VPN["Separate Ubuntu Server VPN lab"]
      REMOTE["Remote VPN client"]
      INTERNET["Untrusted network / Internet"]
      WG["WireGuard VPN server\nwg0 · UDP 51820"]
      FW["UFW host firewall"]
      REMOTE --> INTERNET --> WG
      WG --- FW
    end

    AZ["Azure VNet\nPlanned — not deployed"]
    MON["Central monitoring\nPlanned — not deployed"]
    AZ -. future .- PT
    MON -. future .- PT
```

## Architecture Notes
- The Packet Tracer environment demonstrates departmental segmentation, inter-VLAN routing, DHCP and routed connectivity between the two simulated offices.
- The WireGuard implementation is a separate remote-access VPN lab on Ubuntu Server. It is not a site-to-site tunnel connecting the Packet Tracer offices.
- Azure and central monitoring are roadmap items. Their appearance in this diagram does not indicate deployed resources.
