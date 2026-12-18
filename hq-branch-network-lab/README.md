# HQ–Branch Enterprise Network Configuration (Cisco Packet Tracer)

CCNA course final lab (BKACAD). A 6-router HQ and Branch network configured end to end.

## Topology
![Topology](screenshot/topology.png)
## Addressing Table

| Device | Interface | IPv4 Address | Default Gateway |
|---|---|---|---|
| R1 | G0/0/0 | 172.16.1.1/29 | N/A |
| R1 | S0/1/0 | 172.16.1.9/30 | N/A |
| R1 | S0/1/1 | 192.0.1.2/29 | N/A |
| R2 | G0/0/0 | 10.1.22.1/24 | N/A |
| R2 | G0/0/1 | 172.16.1.2/29 | N/A |
| R3 | G0/0/0 | 10.1.33.1/24 | N/A |
| R3 | G0/0/1 | 172.16.1.3/29 | N/A |
| R4 | G0/0/0 | 10.1.44.1/24 | N/A |
| R4 | S0/1/0 | 172.16.1.21/30 | N/A |
| R4 | S0/1/1 | 172.16.1.14/30 | N/A |
| R5 | S0/1/0 | 172.16.1.17/30 | N/A |
| R5 | S0/1/1 | 172.16.1.13/30 | N/A |
| R5 | S0/2/0 | 172.16.1.10/30 | N/A |
| R6 | G0/0/1.55 | 10.1.55.1/24 | N/A |
| R6 | G0/0/1.66 | 10.1.66.1/24 | N/A |
| R6 | S0/1/0 | 172.16.1.18/30 | N/A |
| R6 | S0/1/1 | 172.16.1.22/30 | N/A |
| SW3 | VLAN 33 | 10.1.33.11/24 | 10.1.33.1 |
| SW5 | VLAN 55 | 10.1.55.11/24 | 10.1.55.1 |
| SW6 | VLAN 66 | 10.1.66.11/24 | 10.1.66.1 |

## VLANs

| VLAN | Name | Network |
|---|---|---|
| 33 | Net3 | 10.1.33.0/24 |
| 55 | Net5 | 10.1.55.0/24 |
| 66 | Net6 | 10.1.66.0/24 |

## Servers and Hosts

| Device | IPv4 Address | Gateway |
|---|---|---|
| DHCP Server 1 | 10.1.22.100/24 | 10.1.22.1 |
| Local Web Server 2 | 10.1.22.101/24 | 10.1.22.1 |
| TFTP Server 3 | 10.1.44.100/24 | 10.1.44.1 |
| LT 5-1 | 10.1.55.55/24 | 10.1.55.1 |
| PC 6-1 | 10.1.66.66/24 | 10.1.66.1 |
| PC 3-1 | DHCP | DHCP |
| Web Server (Internet) | 203.0.1.234/24 | N/A |
## Technologies
- **Switching:** VLAN 33/55/66, 802.1Q trunking, LACP EtherChannel, Rapid-PVST+, Router-on-a-Stick
- **Routing:** Single-area OSPFv2 (process 10), DR election, default route propagation, cost and timer tuning, passive interfaces
- **IP services:** DHCPv4 with relay agent, static NAT, dynamic NAT with PAT, NTP
- **Security:** Port Security, PortFast, DHCP Snooping, standard/extended ACLs
- **Management:** IOS image backup to TFTP

## Verification
| Requirement | Command | Result |
|---|---|---|
| OSPF adjacency | `show ip ospf neighbor` | ![](screenshot/ospf-neighbor.png) |
| NAT | `show ip nat translations` | ![](screenshot/nat-translations.png) |

## How to open
Open `lab.pkt` with Cisco Packet Tracer. Device configs are in `configs/`.c
