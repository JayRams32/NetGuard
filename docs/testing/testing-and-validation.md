# NetGuard Testing and Validation Record

## Purpose
This document records the validation approach for the NetGuard lab. Only mark a test as passed after confirming the result in the relevant simulation or server.

## Test Matrix

| Area | Validation | Expected result | Evidence |
|---|---|---|---|
| VLAN segmentation | Inspect switch VLAN membership and access-port assignments | End devices are assigned to their intended VLANs | Packet Tracer topology and switch output |
| Inter-VLAN routing | Ping the relevant VLAN gateway from an endpoint | Gateway responds where configured | Endpoint ping output |
| DHCP | Renew/request an address on a DHCP client | Client receives an address from the intended subnet and gateway | Client IP configuration |
| Office-to-office routing | Ping a known remote-subnet endpoint | Reachability follows the configured routed path | Ping output and router routing table |
| WireGuard service | Run `sudo wg show` on the Ubuntu server | Interface and peer state are visible | Terminal output |
| VPN transport | Inspect traffic in Wireshark using UDP port 51820 | WireGuard transport packets are identifiable | PCAPNG capture |
| Host firewall | Run `sudo ufw status numbered` | Only intended rules are present | UFW status output |

## Evidence Available in the Repository
- `evidence/screenshots/Packet capture.pcapng`
- `evidence/screenshots/Packets.pcapng`
- `docs/security/wireshark-analysis.md`

The PCAPNG files are packet captures, not screenshots. Open them with Wireshark to inspect packet details.

## Recording Results
For each test, record:
1. Date and lab environment.
2. Exact command or Packet Tracer action.
3. Actual output or observed result.
4. Pass/fail status.
5. Screenshot or capture filename.

Do not mark a test as passed based only on an expected result. Do not infer application-data visibility or VPN peer connectivity from the presence of UDP packets alone.

## Current Scope Limitations
- The office-to-office Packet Tracer connection is routed connectivity, not an encrypted site-to-site VPN.
- The WireGuard VPN is a separate remote-access lab.
- Azure integration, central monitoring and automated alerting are not deployed.
