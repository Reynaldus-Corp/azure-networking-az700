# Lab 01 — Hybrid Hub-and-Spoke Architecture

## Objective

Extend an existing hybrid cloud infrastructure to a second Azure region using Global VNet Peering, a Linux-based Network Virtual Appliance (NVA), and an IPsec Site-to-Site VPN.

## Network Architecture

| Component | Address |
|---|---|
| On-premises network | 192.168.10.0/24 |
| On-premises Linux | 192.168.10.20 |
| Azure Hub VNet | 10.20.0.0/16 |
| Ubuntu strongSwan NVA | 10.20.1.4 |
| Azure web server | 10.20.2.4 |
| Azure Spoke VNet | 10.30.0.0/16 |
| Azure spoke VM | 10.30.1.4 |

## Network Topology

![Hybrid Hub-and-Spoke Architecture](topology.png)

[Download editable Draw.io topology](topology.drawio)

## Implementation

1. Deploy a spoke VNet in a different Azure region.
2. Configure bidirectional Global VNet Peering.
3. Enable forwarded traffic across the peering.
4. Configure a UDR towards the on-premises network through the hub NVA.
5. Verify IP forwarding at the Azure NIC and Linux OS levels.
6. Extend the IPsec Phase 2 selectors to include the spoke VM.
7. Configure the required NSG rules.
8. Validate bidirectional connectivity.

## Troubleshooting

| Issue | Resolution |
|---|---|
| CHILD_SA configuration matching failure | Reloaded configuration, restarted strongSwan and renegotiated the tunnel |
| IPsec Phase 2 proposal mismatch | Aligned encryption, authentication and PFS settings |
| On-premises traffic not reaching the spoke VM | Added an explicit outbound NSG rule on the NVA |
| Spoke-initiated connectivity failure | Reviewed and adjusted reverse-direction security permissions |

### Key Finding

Packet captures confirmed that the Ubuntu NVA successfully decrypted and forwarded IPsec traffic. However, Azure's outbound NSG prevented packets with the original on-premises source IP from reaching the spoke VM.

This demonstrates the importance of understanding the interaction between guest operating system networking and Azure's software-defined networking infrastructure.

## Validation Results

| Test | Result |
|---|---|
| Hub to Spoke | Successful |
| NVA to Spoke | Successful |
| On-premises to Hub | Successful |
| On-premises to Spoke | Successful |
| Spoke to On-premises | Successful |

Final reverse-direction ICMP test:

- Packet loss: 0%
- Average RTT: 205.2 ms

## Lessons Learned

- Global VNet Peering and forwarded traffic.
- NVA-based transit routing.
- User-defined routes and effective routes.
- Stateful NSG filtering.
- IPsec negotiation and traffic selectors.
- Packet capture-based troubleshooting.

## Security Considerations

Legacy IKEv1 and DES settings were retained for lab compatibility only. Production deployments should use modern cryptographic algorithms and IKEv2.

## Reference

Microsoft Learn — AZ-700: Design and Implement Microsoft Azure Network Solutions.
