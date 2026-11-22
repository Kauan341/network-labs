# 02 - IPv4 Communication Types

## Objective

Observe unicast, broadcast and multicast in one small routed network built in Cisco Packet Tracer.

| Type | Use case in this lab |
|------|----------------------|
| Unicast | ping between hosts in different subnets |
| Broadcast | DHCP Discover from a client with no IP yet |
| Multicast | OSPF Hello between routers (224.0.0.5) |

---

## Topology

![Network Topology](topology.png)

---

## Devices

- 2 Cisco 2901 routers (Router0 as R1, Router1 as R2)
- 2 Cisco 2960 switches
- 4 PCs
- 1 Server

---

## IP Configuration

| Device | Interface | IP Address | Subnet Mask | Gateway |
|--------|-----------|------------|-------------|---------|
| R1 | G0/0 | 192.168.1.1 | 255.255.255.0 | - |
| R1 | G0/1 | 10.0.0.1 | 255.255.255.252 | - |
| R2 | G0/0 | 10.0.0.2 | 255.255.255.252 | - |
| R2 | G0/1 | 192.168.2.1 | 255.255.255.0 | - |
| Server0 | Fa0 | 192.168.1.2 | 255.255.255.0 | 192.168.1.1 |
| PC0 | Fa0 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| PC1 | Fa0 | DHCP (192.168.1.100) | 255.255.255.0 | 192.168.1.1 |
| PC2 | Fa0 | DHCP (192.168.1.101) | 255.255.255.0 | 192.168.1.1 |
| PC3 | Fa0 | 192.168.2.10 | 255.255.255.0 | 192.168.2.1 |

---

## Router Configuration

**R1**
```
hostname R1
interface g0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
interface g0/1
 ip address 10.0.0.1 255.255.255.252
 no shutdown
router ospf 1
 network 192.168.1.0 0.0.0.255 area 0
 network 10.0.0.0 0.0.0.3 area 0
```

**R2**
```
hostname R2
interface g0/0
 ip address 10.0.0.2 255.255.255.252
 no shutdown
interface g0/1
 ip address 192.168.2.1 255.255.255.0
 no shutdown
router ospf 1
 network 192.168.2.0 0.0.0.255 area 0
 network 10.0.0.0 0.0.0.3 area 0
```

**DHCP pool (Server0, Services > DHCP):** gateway 192.168.1.1, start IP 192.168.1.100, mask 255.255.255.0, up to 100 users.

---

## Unicast Test

Ping from PC0 (192.168.1.10) to PC3 (192.168.2.10), which is in a different subnet.

The ping received 4/4 replies with TTL 126. The PC starts at 128 and each router decrements it by 1, so the packet crossed two routers. On the first run, the first request timed out while ARP resolved the gateway.

![Ping Test](pingtest.png)

---

## Broadcast Test

PC2 was switched to DHCP in Simulation Mode and the DHCP Discover was captured.

- Source IP `0.0.0.0`, destination IP `255.255.255.255`
- Destination MAC `FFFF.FFFF.FFFF`, UDP port 68 to 67
- PC2 received `192.168.1.101` with gateway `192.168.1.1`

![DHCP Discover](dhcp_discover.png)

![DHCP Result](dhcp_result.png)

---

## Multicast Test

OSPF adjacency between R1 and R2 reached FULL, and each router learned the other LAN.

- R1: `O 192.168.2.0/24 [110/2] via 10.0.0.2`
- R2: `O 192.168.1.0/24 [110/2] via 10.0.0.1`

![OSPF R1](ospf_r1.png)

![OSPF R2](ospf_r2.png)

The OSPF Hello sent by R1 (10.0.0.1) goes to `224.0.0.5` with the multicast MAC `0100.5E00.0005`. Only devices running OSPF process it.

![OSPF Hello](ospf_hello.png)

---

## Troubleshooting

PC0 lost its static address after a failed DHCP request and fell back to `169.254.165.45/16` (APIPA) with no gateway, so it could not reach the LAN. Reapplying `192.168.1.10/255.255.255.0` with gateway `192.168.1.1` fixed it.

---

## Concepts Practiced

- Unicast, Broadcast and Multicast
- ARP
- DHCP (Discover)
- Basic Routing
- OSPF (Hello, adjacency)
- TTL
- Basic Troubleshooting
