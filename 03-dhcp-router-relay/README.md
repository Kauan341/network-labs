# 03 - DHCP on a Router and DHCP Relay

## Objective

Move the DHCP service from the server to the router, and show why a client in another subnet only gets an address when the router relays the request (`ip helper-address`).

| Step | What it shows |
|------|---------------|
| DHCP pool on R1 | the router can act as a DHCP server for its own LAN |
| PC3 without relay | a DHCP Discover (broadcast) does not cross a router |
| PC3 with relay | `ip helper-address` forwards the request to the DHCP server as unicast |

---

## Topology

![Network Topology](topology.png)

Same topology as Lab 02. The DHCP service on Server0 was turned off, so R1 is now the only DHCP server.

---

## Devices

- 2 Cisco 2901 routers (Router0 as R1, Router1 as R2)
- 2 Cisco 2960 switches
- 4 PCs
- 1 Server (DHCP service off)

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
| PC1 | Fa0 | DHCP (192.168.1.11) | 255.255.255.0 | 192.168.1.1 |
| PC2 | Fa0 | DHCP (192.168.1.12) | 255.255.255.0 | 192.168.1.1 |
| PC3 | Fa0 | DHCP (192.168.2.11) | 255.255.255.0 | 192.168.2.1 |

---

## DHCP Configuration

**R1: pool for LAN A**
```
ip dhcp excluded-address 192.168.1.1 192.168.1.10
ip dhcp pool LAN-A
 network 192.168.1.0 255.255.255.0
 default-router 192.168.1.1
 dns-server 192.168.1.1
```

**R1: pool for LAN B**
```
ip dhcp excluded-address 192.168.2.1 192.168.2.10
ip dhcp pool LAN-B
 network 192.168.2.0 255.255.255.0
 default-router 192.168.2.1
 dns-server 192.168.1.2
```

The excluded range keeps the gateway, the server and PC0 out of the pool, so the first lease is `.11`.

![DHCP pool on R1](dhcp_pool_config.png)

PC1 and PC2 received `192.168.1.11` and `192.168.1.12`:

![DHCP binding](dhcp_binding.png)

---

## Test Without Relay

PC3 was switched to DHCP before configuring the relay. It did not receive an address and fell back to `169.254.75.153/16` (APIPA).

![PC3 without relay](no_relay_fail.png)

In Simulation Mode (DHCP filter), the Discover leaves PC3, goes through Switch1 and is dropped at R2.

![Discover dropped at R2](sim_discover_r2.png)

---

## Relay Configuration

**R2, on the interface facing PC3**
```
interface g0/1
 ip helper-address 10.0.0.1
```

R2 receives the broadcast Discover and forwards it as unicast to 10.0.0.1 (R1). R1 picks the LAN-B pool based on the subnet the request came from.

![Relay on R2](relay_config.png)

---

## Test With Relay

After the relay, PC3 received `192.168.2.11` with gateway `192.168.2.1`.

![PC3 with relay](relay_success.png)

R1 now holds leases for both subnets:

![DHCP binding, both subnets](dhcp_binding2.png)

---

## Connectivity Test

Ping from PC3 to PC0 (192.168.1.10) and to Server0 (192.168.1.2). Both returned 4/4 replies with TTL 126, so the packets crossed two routers.

![Ping Test](pingtest.png)

---

## Troubleshooting

PC3 got `169.254.75.153` before the relay because a router does not forward broadcasts, so the Discover never reached the DHCP server on R1. Adding `ip helper-address` on the R2 interface facing PC3 fixed it.

The helper-address was first applied by mistake on R1 `g0/1` (the link between routers). It was removed with `no ip helper-address 10.0.0.1` and applied on R2 `g0/1`, the interface that receives the client broadcast.

---

## Concepts Practiced

- DHCP server on a Cisco router
- Excluded addresses and DHCP pools
- DHCP relay (`ip helper-address`)
- Broadcast limits at the router
- APIPA
- Simulation Mode
- Basic Troubleshooting
