# Network Labs

Hands-on networking labs built with Cisco Packet Tracer while studying for the CCNA.

Each lab is a small, self-contained scenario: a topology, a goal, the configuration I applied, how I tested it and what I learned. The labs get harder step by step and focus on situations close to real IT support and infrastructure work.

## Labs

| # | Lab | Topics | Status |
|---|-----|--------|--------|
| 01 | [LAN Fundamentals](./01-lan-fundamentals/) | IPv4 addressing, switches, ICMP, basic troubleshooting | ✅ Completed |
| 02 | [IPv4 Communication Types](./02-ipv4-communication-types/) | Unicast, broadcast, multicast, DHCP, OSPF Hello | ✅ Completed |
| 03 | [DHCP on a Router and Relay](./03-dhcp-router-relay/) | DHCP pools, excluded addresses, ip helper-address | ✅ Completed |
| 04 | Subnetting and VLSM | Subnet design, VLSM, addressing plan | 📋 Planned |
| 05 | VLANs and Trunking | VLANs, trunk ports, inter-VLAN routing | 📋 Planned |
| 06 | Static Routing | Static routes, default route, static vs dynamic | 📋 Planned |
| 07 | Troubleshooting Scenarios | Broken networks to diagnose step by step | 📋 Planned |

## Lab structure

Every lab folder follows the same layout:

```
NN-lab-name/
├── README.md     # objective, topology, config, tests, troubleshooting
├── *.pkt         # Packet Tracer file
└── *.png         # screenshots
```

## Goal

Build a solid base in networking, Windows and Linux administration, then move toward network operations and, later, security.
