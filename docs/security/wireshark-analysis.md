# Wireshark Traffic Analysis

## 1. Objective

Wireshark was used to capture and inspect network traffic generated during the NetGuard WireGuard VPN implementation. The objective was to collect evidence of VPN network activity and understand how encrypted VPN traffic appears during packet inspection.

## 2. Environment

- VPN technology: WireGuard
- VPN interface: wg0
- VPN transport: UDP
- WireGuard listening port: 51820
- Packet analysis tool: Wireshark
- Evidence format: PCAPNG

## 3. Evidence Collected

The following packet captures were saved in the project repository:

- `evidence/screenshots/Packet capture.pcapng`
- `evidence/screenshots/Packets.pcapng`

These files contain captured network traffic and can be reopened in Wireshark for further inspection.

## 4. Analysis

WireGuard uses UDP to transport VPN traffic. The packet capture provides a view of the network traffic exchanged during VPN operation.

WireGuard encrypts traffic passing through the VPN tunnel. Consequently, packet inspection of the transport traffic does not expose the original protected application data as readable plaintext.

The capture files provide supporting evidence for the network traffic investigation and can be used for further analysis of packet addresses, protocols, ports and traffic patterns.

## 5. Security Significance

Packet analysis helps administrators understand network communication, identify unexpected traffic and investigate connectivity problems.

Encryption is an important part of VPN security because it protects data travelling through an untrusted network from being read by unauthorised parties.

## 6. Conclusion

Wireshark was used to capture and preserve network traffic associated with the NetGuard WireGuard implementation. The PCAPNG files are retained as project evidence and support the practical investigation of VPN traffic and network security.

