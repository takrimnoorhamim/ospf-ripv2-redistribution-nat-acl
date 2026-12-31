# Route Redistribution Between RIPv2 and OSPF Networks with NAT/PAT and ACL

**Designed, configured and verified in Cisco Packet Tracer.**

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?logo=cisco&logoColor=white)
![OSPF](https://img.shields.io/badge/Routing-OSPF%20%2B%20RIPv2-success)
![Security](https://img.shields.io/badge/Security-NAT%2FPAT%20%7C%20ACL-red)

![Network topology](images/fig-01.png)

## Contents
- [Overview](#overview)
- [Task 1: Network Diagram and IP Addressing Scheme](#task-1-network-diagram-and-ip-addressing-scheme)
- [Task 2: PC1 Configuration](#task-2-pc1-configuration)
- [Task 3: Melbourne Router Configuration](#task-3-melbourne-router-configuration)
- [Task 4: PC2 Configuration](#task-4-pc2-configuration)
- [Task 5: Sydney Router Configuration](#task-5-sydney-router-configuration)
- [Task 6: PC3 Configuration](#task-6-pc3-configuration)
- [Task 7: Perth Router Configuration](#task-7-perth-router-configuration)
- [Task 8: Server1 Configuration](#task-8-server1-configuration)
- [Task 9: ISP Router Configuration](#task-9-isp-router-configuration)
- [Task 10: Router and PC Interfaces Verification](#task-10-router-and-pc-interfaces-verification)
- [Task 11: NAT/PAT Configuration on Boundary Router](#task-11-natpat-configuration-on-boundary-router)
- [Task 12: ACL Configuration](#task-12-acl-configuration)
- [Task 14: Reflective Write-Up](#task-14-reflective-write-up)

## Overview

This report documents the design, configuration and verification of a multi-protocol routing network built in Cisco Packet Tracer. The network connects four routers (Melbourne, Sydney, Perth and ISP), three switches, three PCs and one web/DNS server. Two routing domains are used: a RIPv2 domain on the Melbourne side and an OSPF area 0 domain covering Sydney, Perth and the ISP. Perth acts as the boundary router and redistributes routes between the two protocols. A static default route on the ISP is advertised into OSPF to provide Internet connectivity, NAT/PAT is configured on Perth, and an extended ACL on Melbourne restricts PC1 from reaching Server1.

| Routing domain | Routers / networks | Protocol |
|---|---|---|
| RIPv2 domain | Melbourne; 192.168.1.0/24, 140.108.1.0/30 | RIPv2 (no auto-summary) |
| OSPF domain | Sydney, Perth, ISP; 140.108.2.0/30, 140.108.3.0/30, 192.168.2.0/24, 192.168.3.0/24, 200.1.1.0/24 | OSPF process 1, area 0 |
| Boundary | Perth (connects both domains) | Mutual redistribution RIP and OSPF |
| Internet edge | ISP; default route to Null0 | Static default, default-information originate |

## Task 1: Network Diagram and IP Addressing Scheme

The topology was built in Cisco Packet Tracer according to the diagram given in the assignment. The finished topology is shown below.

![Figure 1: Network topology built in Cisco Packet Tracer](images/fig-01.png)

<p align="center"><em>Figure 1: Network topology built in Cisco Packet Tracer</em></p>

### Devices used

| Qty | Device | Packet Tracer model | Notes |
|---|---|---|---|
| 4 | Routers: Melbourne, Sydney, Perth, ISP | Cisco 1841 | WIC-2T module added to Sydney, Perth and ISP for serial interfaces |
| 3 | Switches: Switch1, Switch2, Switch3 | Cisco 2950-24 | Default configuration |
| 3 | PC1, PC2, PC3 | PC-PT | Static IP addressing |
| 1 | Server1 | Server-PT | HTTP and DNS services |

### Cable types

| Link | Ports | Subnet | Cable type |
|---|---|---|---|
| PC1 to Melbourne | Fa0 to Fa0/1 | 192.168.1.0/24 | Copper cross-over |
| Melbourne to Perth | Fa0/0 to Fa0/0 | 140.108.1.0/30 | Copper cross-over |
| Sydney to Perth | Se0/0/0 to Se0/0/0 | 140.108.2.0/30 | Serial DCE (Sydney is DCE) |
| ISP to Perth | Se0/0/1 to Se0/0/1 | 140.108.3.0/30 | Serial DCE (ISP is DCE) |
| Sydney to Switch1 | Fa0/0 to Fa0/1 | 192.168.2.0/24 | Copper straight-through |
| Switch1 to PC2 | Fa0/2 to Fa0 | 192.168.2.0/24 | Copper straight-through |
| Perth to Switch2 | Fa0/1 to Fa0/1 | 192.168.3.0/24 | Copper straight-through |
| Switch2 to PC3 | Fa0/2 to Fa0 | 192.168.3.0/24 | Copper straight-through |
| ISP to Switch3 | Fa0/0 to Fa0/1 | 200.1.1.0/24 | Copper straight-through |
| Switch3 to Server1 | Fa0/2 to Fa0 | 200.1.1.0/24 | Copper straight-through |

A cross-over cable is used between like devices (PC to router, router to router) and a straight-through cable between unlike devices (router or PC to switch). On the serial links the clock icon in the diagram marks the DCE end, so Sydney and ISP carry the clock rate while Perth is the DTE end of both links.

### IP addressing table

| Device | Interface | IP address | Subnet mask | Default gateway | Connected to |
|---|---|---|---|---|---|
| PC1 | Fa0 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 | Melbourne Fa0/1 |
| Melbourne | Fa0/1 | 192.168.1.1 | 255.255.255.0 | N/A | PC1 |
| Melbourne | Fa0/0 | 140.108.1.1 | 255.255.255.252 | N/A | Perth Fa0/0 |
| Perth | Fa0/0 | 140.108.1.2 | 255.255.255.252 | N/A | Melbourne Fa0/0 |
| Perth | Se0/0/0 | 140.108.2.1 | 255.255.255.252 | N/A | Sydney Se0/0/0 |
| Perth | Se0/0/1 | 140.108.3.1 | 255.255.255.252 | N/A | ISP Se0/0/1 |
| Perth | Fa0/1 | 192.168.3.1 | 255.255.255.0 | N/A | Switch2 Fa0/1 |
| Sydney | Se0/0/0 | 140.108.2.2 | 255.255.255.252 | N/A | Perth Se0/0/0 |
| Sydney | Fa0/0 | 192.168.2.1 | 255.255.255.0 | N/A | Switch1 Fa0/1 |
| PC2 | Fa0 | 192.168.2.10 | 255.255.255.0 | 192.168.2.1 | Switch1 Fa0/2 |
| PC3 | Fa0 | 192.168.3.10 | 255.255.255.0 | 192.168.3.1 | Switch2 Fa0/2 |
| ISP | Se0/0/1 | 140.108.3.2 | 255.255.255.252 | N/A | Perth Se0/0/1 |
| ISP | Fa0/0 | 200.1.1.1 | 255.255.255.0 | N/A | Switch3 Fa0/1 |
| Server1 | Fa0 | 200.1.1.10 | 255.255.255.0 | 200.1.1.1 | Switch3 Fa0/2 |

### Other information

| Item | Value |
|---|---|
| RIP | Version 2, auto-summary disabled (Melbourne and Perth) |
| OSPF | Process 1, area 0. Router IDs: Sydney 2.2.2.2, Perth 3.3.3.3, ISP 4.4.4.4 |
| Redistribution | On Perth: RIP into OSPF (subnets) and OSPF into RIP (metric 2) |
| Default route | ISP: 0.0.0.0/0 to Null0, advertised with default-information originate |
| NAT/PAT | Perth: Fa0/0, Fa0/1 and Se0/0/0 inside, Se0/0/1 outside; ACL 1; overload on Se0/0/1 |
| ACL | Melbourne Fa0/1 inbound: BLOCK_PC1_TO_SERVER1 |
| DNS server / web name | 200.1.1.10 / www.takrim.com |
| DCE clock rate | 64000 on Sydney Se0/0/0 and ISP Se0/0/1 |

## Task 2: PC1 Configuration

PC1 was given a static IP address from the 192.168.1.0/24 network. Its default gateway is the Melbourne Fa0/1 interface, and its DNS server is Server1.

| Setting | Value |
|---|---|
| IP address | 192.168.1.10 |
| Subnet mask | 255.255.255.0 |
| Default gateway | 192.168.1.1 |
| DNS server | 200.1.1.10 |

![Figure 2: PC1: Desktop > IP Configuration (static settings)](images/fig-02.png)

<p align="center"><em>Figure 2: PC1: Desktop > IP Configuration (static settings)</em></p>

The first hop of the tracert from PC1 (Task 10.3) is 192.168.1.1, which confirms that the default gateway is configured correctly and reachable.

## Task 3: Melbourne Router Configuration

The router was renamed Melbourne, both interfaces were addressed and enabled, and RIP version 2 was configured.

```text
enable
configure terminal
hostname Melbourne
interface fa0/1
 ip address 192.168.1.1 255.255.255.0
 no shutdown
interface fa0/0
 ip address 140.108.1.1 255.255.255.252
 no shutdown
exit
router rip
 version 2
 no auto-summary
 network 192.168.1.0
 network 140.108.1.0
end
write memory
```

- `hostname Melbourne` sets the device name.
- `ip address ...` / `no shutdown` assigns the address and brings the interface up. Fa0/1 is the LAN gateway for PC1 and Fa0/0 is the link towards Perth.
- `version 2` / `no auto-summary` enables RIPv2, which carries subnet masks, and stops RIP summarising the /30 and /24 subnets to their classful boundaries.

![Figure 3: Melbourne configuration (hostname, interfaces and RIPv2)](images/fig-03.png)

<p align="center"><em>Figure 3: Melbourne configuration (hostname, interfaces and RIPv2)</em></p>

## Task 4: PC2 Configuration

PC2 is in the 192.168.2.0/24 network behind the Sydney router.

| Setting | Value |
|---|---|
| IP address | 192.168.2.10 |
| Subnet mask | 255.255.255.0 |
| Default gateway | 192.168.2.1 |
| DNS server | 200.1.1.10 |

![Figure 4: PC2: Desktop > IP Configuration (static settings)](images/fig-04.png)

<p align="center"><em>Figure 4: PC2: Desktop > IP Configuration (static settings)</em></p>

The first hop of the tracert from PC2 (Task 10.3) is 192.168.2.1, confirming the gateway setting.

## Task 5: Sydney Router Configuration

The router was renamed Sydney, its interfaces were addressed and enabled, and OSPF area 0 was configured. Sydney is the DCE end of the link to Perth, so the clock rate is set on Se0/0/0.

```text
enable
configure terminal
hostname Sydney
interface se0/0/0
 ip address 140.108.2.2 255.255.255.252
 clock rate 64000
 no shutdown
interface fa0/0
 ip address 192.168.2.1 255.255.255.0
 no shutdown
exit
router ospf 1
 router-id 2.2.2.2
 network 140.108.2.0 0.0.0.3 area 0
 network 192.168.2.0 0.0.0.255 area 0
end
write memory
```

- The clock rate 64000 command is only needed on the DCE end of a serial link.
- OSPF network statements use wildcard masks: 0.0.0.3 for the /30 link and 0.0.0.255 for the /24 LAN.
- The OSPF log message at the end of the screenshot shows the adjacency with neighbour 3.3.3.3 (Perth) reaching FULL.

![Figure 5: Sydney configuration (interfaces, clock rate and OSPF area 0)](images/fig-05.png)

<p align="center"><em>Figure 5: Sydney configuration (interfaces, clock rate and OSPF area 0)</em></p>

## Task 6: PC3 Configuration

PC3 is in the 192.168.3.0/24 network behind the Perth router.

| Setting | Value |
|---|---|
| IP address | 192.168.3.10 |
| Subnet mask | 255.255.255.0 |
| Default gateway | 192.168.3.1 |
| DNS server | 200.1.1.10 |

![Figure 6: PC3: Desktop > IP Configuration (static settings)](images/fig-06.png)

<p align="center"><em>Figure 6: PC3: Desktop > IP Configuration (static settings)</em></p>

The first hop of the tracert from PC3 (Task 10.3) is 192.168.3.1, confirming the gateway setting.

## Task 7: Perth Router Configuration

Perth is the boundary router between the RIPv2 and OSPF domains. It was configured with all four interface addresses, OSPF area 0, RIPv2, and redistribution in both directions.

```text
enable
configure terminal
hostname Perth
interface fa0/0
 ip address 140.108.1.2 255.255.255.252
 no shutdown
interface se0/0/0
 ip address 140.108.2.1 255.255.255.252
 no shutdown
interface se0/0/1
 ip address 140.108.3.1 255.255.255.252
 no shutdown
interface fa0/1
 ip address 192.168.3.1 255.255.255.0
 no shutdown
exit
router ospf 1
 router-id 3.3.3.3
 network 140.108.2.0 0.0.0.3 area 0
 network 140.108.3.0 0.0.0.3 area 0
 network 192.168.3.0 0.0.0.255 area 0
 redistribute rip subnets
exit
router rip
 version 2
 no auto-summary
 network 140.108.1.0
 redistribute ospf 1 metric 2
end
write memory
```

- `redistribute rip subnets` injects the RIP-learned networks (192.168.1.0/24 and 140.108.1.0/30) into OSPF. The subnets keyword includes classless subnets.
- `redistribute ospf 1 metric 2` injects the OSPF-learned networks and the default route into RIP. RIP needs a seed metric, otherwise redistributed routes are treated as unreachable.
- No clock rate is configured on Perth because it is the DTE end of both serial links.

![Figure 7: Perth configuration (interfaces, OSPF, RIPv2 and redistribution)](images/fig-07.png)

<p align="center"><em>Figure 7: Perth configuration (interfaces, OSPF, RIPv2 and redistribution)</em></p>

## Task 8: Server1 Configuration

Server1 was given a static address in the 200.1.1.0/24 network, with the ISP Fa0/0 address as its gateway. The HTTP and DNS services were then enabled.

| Setting | Value |
|---|---|
| IP address | 200.1.1.10 |
| Subnet mask | 255.255.255.0 |
| Default gateway | 200.1.1.1 |
| DNS server | 200.1.1.10 |
| HTTP service | On, custom index.html (web page titled "The Packet Journey") |
| DNS service | On, A record: www.takrim.com = 200.1.1.10 |

![Figure 8: Server1: Desktop > IP Configuration (static settings)](images/fig-08.png)

<p align="center"><em>Figure 8: Server1: Desktop > IP Configuration (static settings)</em></p>

![Figure 9: Server1: Services > HTTP, custom index.html](images/fig-09.png)

<p align="center"><em>Figure 9: Server1: Services > HTTP, custom index.html</em></p>

![Figure 10: Server1: Services > DNS, A record for www.takrim.com](images/fig-10.png)

<p align="center"><em>Figure 10: Server1: Services > DNS, A record for www.takrim.com</em></p>

The DNS server address 200.1.1.10 was also entered on PC1, PC2 and PC3 (Tasks 2, 4 and 6). The customised web page is a table-based design, because the Packet Tracer browser supports only basic HTML. It shows the student name and course, the three stages of the routing design and the server status. Each PC opened the page using the name www.takrim.com, which proves that both DNS name resolution and HTTP work across the network.

![Figure 11: PC1 browsing to http://www.takrim.com](images/fig-11.png)

<p align="center"><em>Figure 11: PC1 browsing to http://www.takrim.com</em></p>

![Figure 12: PC2 browsing to http://www.takrim.com](images/fig-12.png)

<p align="center"><em>Figure 12: PC2 browsing to http://www.takrim.com</em></p>

![Figure 13: PC3 browsing to http://www.takrim.com](images/fig-13.png)

<p align="center"><em>Figure 13: PC3 browsing to http://www.takrim.com</em></p>

## Task 9: ISP Router Configuration

The ISP router connects the internal network to the Internet. It is the DCE end of the link to Perth, so the clock rate is set on Se0/0/1. A static default route (gateway of last resort) was created and then advertised to all OSPF neighbours.

```text
enable
configure terminal
hostname ISP
interface se0/0/1
 ip address 140.108.3.2 255.255.255.252
 clock rate 64000
 no shutdown
interface fa0/0
 ip address 200.1.1.1 255.255.255.0
 no shutdown
exit
ip route 0.0.0.0 0.0.0.0 null0
router ospf 1
 router-id 4.4.4.4
 network 140.108.3.0 0.0.0.3 area 0
 network 200.1.1.0 0.0.0.255 area 0
 default-information originate
end
write memory
```

- The topology has no real Internet link, so the default route points to Null0 to represent the Internet.
- `default-information originate` makes the ISP advertise 0.0.0.0/0 into OSPF. Perth then passes it to Melbourne through the RIP redistribution.
- The OSPF log message shows the adjacency with neighbour 3.3.3.3 (Perth) reaching FULL.

![Figure 14: ISP configuration (interfaces, default route and OSPF)](images/fig-14.png)

<p align="center"><em>Figure 14: ISP configuration (interfaces, default route and OSPF)</em></p>

## Task 10: Router and PC Interfaces Verification

### 10.1 Interface and routing table verification

The show ip interface brief and show ip route commands were run on every router.

**Melbourne.** Both active interfaces are up/up. Melbourne learns the 192.168.2.0/24, 192.168.3.0/24 and 200.1.1.0/24 networks through RIP (R), plus a RIP-learned default route (R*) via 140.108.1.2.

![Figure 15: Melbourne: show ip interface brief and show ip route](images/fig-15.png)

<p align="center"><em>Figure 15: Melbourne: show ip interface brief and show ip route</em></p>

**Sydney.** Serial0/0/0 and FastEthernet0/0 are up/up. The RIP networks 192.168.1.0/24 and 140.108.1.0/30 appear as O E2 (OSPF external type 2) routes, which proves that redistribution into OSPF works. The default route is received as O*E2 0.0.0.0/0.

![Figure 16: Sydney: show ip interface brief and show ip route](images/fig-16.png)

<p align="center"><em>Figure 16: Sydney: show ip interface brief and show ip route</em></p>

**Perth.** All four interfaces are up/up. 192.168.1.0/24 is learned through RIP (R), and 192.168.2.0/24 and 200.1.1.0/24 are learned through OSPF (O). The default route is O*E2 via 140.108.3.2.

![Figure 17: Perth: show ip interface brief and show ip route](images/fig-17.png)

<p align="center"><em>Figure 17: Perth: show ip interface brief and show ip route</em></p>

**ISP.** Serial0/0/1 and FastEthernet0/0 are up/up. The ISP has the static default route (S*) to Null0 and learns the internal networks through OSPF. The RIP networks appear as O E2 routes.

![Figure 18: ISP: show ip interface brief and show ip route](images/fig-18.png)

<p align="center"><em>Figure 18: ISP: show ip interface brief and show ip route</em></p>

### 10.2 Routing protocol and neighbour verification

**Melbourne.** show ip protocols confirms RIP version 2 with automatic summarisation disabled, and the update source 140.108.1.2 (Perth).

![Figure 19: Melbourne: show ip protocols](images/fig-19.png)

<p align="center"><em>Figure 19: Melbourne: show ip protocols</em></p>

**Sydney.** OSPF process 1 with router ID 2.2.2.2 is running in one normal area. The neighbour table shows Perth (3.3.3.3) in the FULL state on Serial0/0/0.

![Figure 20: Sydney: show ip protocols and show ip ospf neighbor](images/fig-20.png)

<p align="center"><em>Figure 20: Sydney: show ip protocols and show ip ospf neighbor</em></p>

**Perth.** Perth runs both RIP and OSPF. The output says it redistributes OSPF into RIP and RIP into OSPF, and that it is an autonomous system boundary router. RIP also sends updates on the serial interfaces because its network statement is classful, which is harmless as no RIP neighbours exist there. Perth has FULL adjacencies with both Sydney (2.2.2.2) and ISP (4.4.4.4).

![Figure 21: Perth: show ip protocols (RIP and OSPF)](images/fig-21.png)

<p align="center"><em>Figure 21: Perth: show ip protocols (RIP and OSPF)</em></p>

![Figure 22: Perth: show ip ospf neighbor](images/fig-22.png)

<p align="center"><em>Figure 22: Perth: show ip ospf neighbor</em></p>

**ISP.** OSPF process 1 with router ID 4.4.4.4 runs on 140.108.3.0/30 and 200.1.1.0/24, and the neighbour table shows Perth (3.3.3.3) in the FULL state on Serial0/0/1.

![Figure 23: ISP: show ip protocols and show ip ospf neighbor](images/fig-23.png)

<p align="center"><em>Figure 23: ISP: show ip protocols and show ip ospf neighbor</em></p>

### 10.3 End-to-end connectivity (ping and tracert)

Ping and tracert were run from each PC to Server1 and to other PCs. In the PC1 and PC2 tests the first echo request timed out, which is the normal delay while ARP resolves the next hop. All following packets succeeded.

| Source | Destination | Result | Path (tracert) |
|---|---|---|---|
| PC1 | Server1 200.1.1.10 | Success, 3 of 4 replies (first request timed out) | 192.168.1.1, 140.108.1.2, 140.108.3.2, 200.1.1.10 |
| PC1 | PC2 192.168.2.10 | Success, 3 of 4 replies (first request timed out) | Across Melbourne, Perth and Sydney |
| PC2 | PC3 192.168.3.10 | Success, 3 of 4 replies (first request timed out) | Across Sydney and Perth |
| PC2 | Server1 200.1.1.10 | Success, 4 of 4 replies | 192.168.2.1, 140.108.2.1, 140.108.3.2, 200.1.1.10 |
| PC3 | PC1 192.168.1.10 | Success, 4 of 4 replies | Across Perth and Melbourne |
| PC3 | Server1 200.1.1.10 | Success, 4 of 4 replies | 192.168.3.1, 140.108.3.2, 200.1.1.10 |

![Figure 24: PC1: ping to Server1 and PC2, and tracert to Server1](images/fig-24.png)

<p align="center"><em>Figure 24: PC1: ping to Server1 and PC2, and tracert to Server1</em></p>

![Figure 25: PC2: ping to PC3 and Server1, and tracert to Server1](images/fig-25.png)

<p align="center"><em>Figure 25: PC2: ping to PC3 and Server1, and tracert to Server1</em></p>

![Figure 26: PC3: ping to PC1 and Server1, and tracert to Server1](images/fig-26.png)

<p align="center"><em>Figure 26: PC3: ping to PC1 and Server1, and tracert to Server1</em></p>

The tracert outputs show that every PC reaches Server1 along the expected path. This proves that the RIPv2 domain, the OSPF domain, the redistribution on Perth and the default route all work together.

## Task 11: NAT/PAT Configuration on Boundary Router

NAT with overload (PAT) was configured on Perth so that all internal hosts share the single address of the outside interface Se0/0/1 (140.108.3.1) when they go towards the ISP.

```text
enable
configure terminal
! Standard ACL for the internal networks
access-list 1 permit 192.168.1.0 0.0.0.255
access-list 1 permit 192.168.2.0 0.0.0.255
access-list 1 permit 192.168.3.0 0.0.0.255
! Mark inside and outside interfaces
interface fa0/0
 ip nat inside
interface se0/0/0
 ip nat inside
interface fa0/1
 ip nat inside
interface se0/0/1
 ip nat outside
exit
! PAT using the outside interface address
ip nat inside source list 1 interface se0/0/1 overload
end
write memory
```

- Access list 1 only selects which internal networks may be translated.
- Fa0/0, Fa0/1 and Se0/0/0 face the internal networks (inside). Se0/0/1 faces the ISP (outside).
- The overload keyword makes many private addresses share one public address, with the router tracking each session by port number.

![Figure 27: Perth: NAT inside/outside interfaces, standard ACL and PAT rule](images/fig-27.png)

<p align="center"><em>Figure 27: Perth: NAT inside/outside interfaces, standard ACL and PAT rule</em></p>

### Verification

The first verification, run before any traffic had crossed Perth after the configuration, showed an empty translation table and the standard ACL 1 entries. NAT entries are only created when a packet is actually translated.

![Figure 28: Perth: show ip nat translations, show ip nat statistics and show access-lists](images/fig-28.png)

<p align="center"><em>Figure 28: Perth: show ip nat translations, show ip nat statistics and show access-lists</em></p>

The configuration was re-applied and checked with show running-config | include nat, which shows the three inside interfaces, the outside interface and the overload rule.

![Figure 29: Perth: NAT configuration re-applied and checked with show running-config | include nat](images/fig-29.png)

<p align="center"><em>Figure 29: Perth: NAT configuration re-applied and checked with show running-config | include nat</em></p>

The translation table was cleared with clear ip nat translation * and a ping was sent from PC3 to Server1. The table now shows ICMP translations where the inside local address 192.168.3.10 is translated to the inside global address 140.108.3.1, and the statistics show 4 dynamic translations and 4 hits.

![Figure 30: Perth: NAT translations after a ping from PC3 to Server1](images/fig-30.png)

<p align="center"><em>Figure 30: Perth: NAT translations after a ping from PC3 to Server1</em></p>

## Task 12: ACL Configuration

An extended ACL was created on Melbourne, the router closest to PC1, to stop PC1 (192.168.1.10) from reaching Server1 (200.1.1.10). It was applied inbound on Fa0/1, the interface facing PC1, so the traffic is dropped as early as possible.

```text
enable
configure terminal
ip access-list extended BLOCK_PC1_TO_SERVER1
 deny ip host 192.168.1.10 host 200.1.1.10
 permit ip any any
exit
interface fa0/1
 ip access-group BLOCK_PC1_TO_SERVER1 in
end
write memory
```

- Line 10 denies all IP traffic from PC1 to Server1.
- Line 20, permit ip any any, is required because every ACL ends with an implicit deny. Without it PC1 would lose all connectivity.

![Figure 31: Melbourne: extended ACL configuration and show access-lists (with match counters)](images/fig-31.png)

<p align="center"><em>Figure 31: Melbourne: extended ACL configuration and show access-lists (with match counters)</em></p>

### Verification

From PC1, the ping to Server1 fails with "Destination host unreachable" returned by Melbourne (192.168.1.1), while the ping to PC2 still works. This shows that only Server1 is blocked. The match counters in the previous figure confirm that the deny line (12 matches) and permit line (4 matches) are being hit.

![Figure 32: PC1: ping to Server1 fails, ping to PC2 succeeds](images/fig-32.png)

<p align="center"><em>Figure 32: PC1: ping to Server1 fails, ping to PC2 succeeds</em></p>

The Packet Tracer event list gives the same result: a ping from PC2 to Server1 is successful and a ping from PC1 to Server1 fails.

![Figure 33: Packet Tracer event list: PC2 to Server1 successful, PC1 to Server1 failed](images/fig-33.png)

<p align="center"><em>Figure 33: Packet Tracer event list: PC2 to Server1 successful, PC1 to Server1 failed</em></p>

## Task 14: Reflective Write-Up

### What I learned

This simulation gave me a practical understanding of how different routing protocols can work together in one network. RIPv2 and OSPF cannot exchange routes on their own, so the boundary router Perth has to run both and redistribute between them. I learned that each protocol needs its own settings for this: OSPF needs the subnets keyword to carry classless subnets, and RIP needs a seed metric, otherwise redistributed routes are treated as unreachable. In the routing tables I could see the result, with RIP networks appearing as O E2 routes on Sydney and ISP, and OSPF networks appearing as R routes on Melbourne.

I also learned how serial links work. Only the DCE end provides the clock, so the clock rate command belongs on Sydney and ISP and not on Perth. Advertising a default route with a static route and default-information originate showed me how one router can provide Internet reachability to every other router. Configuring PAT taught me how the inside and outside interfaces work together with an ACL so that many private hosts share one public address. The extended ACL taught me that rules are checked from top to bottom, that there is an implicit deny at the end, and that placing the ACL close to the source stops unwanted traffic early.

Finally, I learned a verification routine: check interfaces with show ip interface brief, then routes with show ip route, then protocols and neighbours, and finally test with ping and tracert. The tracert outputs confirmed the actual path each packet takes.

### Challenges faced and how I solved them

- Serial DCE direction. I first connected the serial cables with Perth as the DCE end, but the clock icons in the assignment diagram are on Sydney and ISP. I found the difference by comparing my Packet Tracer screenshot with the diagram, deleted both serial cables and redrew them with Sydney and ISP clicked first. I then moved the clock rate command to those two routers.
- Empty NAT table. After configuring PAT, show ip nat translations showed nothing and the statistics showed no hits. I first checked show running-config | include nat to confirm that the rule and the inside and outside interfaces were all configured. I then realised that NAT entries only appear when traffic is actually translated. I cleared the table, pinged Server1 from PC3 and the translations appeared. The lesson is to generate traffic before verifying NAT.
- First ping lost. The first echo request in several ping tests timed out, which showed as 25% packet loss. I realised this was ARP resolving the next hop and not a routing fault, because every later packet succeeded and the tracert completed.
- ACL behaviour. I had to decide where to apply the ACL and make sure it did not block everything. I applied it inbound on Melbourne Fa0/1 and added permit ip any any at the end. I tested both a blocked path (PC1 to Server1) and allowed paths (PC1 to PC2, PC2 to Server1), and used the match counters in show access-lists as evidence.
- Web page design. The Packet Tracer browser only supports basic HTML, so I built the page with tables and font colours instead of modern CSS, and checked it from all three PCs.

### Improvements and future application

If I repeated this project I would improve security and resilience. On the routing side I would make the LAN-facing interfaces passive, add authentication to RIP and OSPF, and add a second path, for example a link between Sydney and the ISP, so the network keeps working if one link fails. The default route would point to a real ISP next hop and not Null0, with a backup floating static route. For device security I would add enable secret passwords, SSH instead of console-only access, and banners. For NAT I would add a static NAT entry for Server1 so it can be reached from outside, and for the ACL I would allow only the needed services (HTTP and DNS) to Server1 and log denied packets. A better policy than blocking a single host would be to allow only approved subnets, which scales better in a larger network. I would also keep a backup of each running configuration and document every change.

These skills apply directly to real work. Companies that merge networks often end up running different routing protocols and need redistribution at the boundary. Almost every office uses PAT at the Internet edge, and ACLs are used daily to separate departments and protect servers. The verification routine I practised here is the same one I would use to troubleshoot a real network fault.

## Repository Structure

```text
ospf-ripv2-redistribution-nat-acl/
├── README.md
├── BIT2384_Sep2026_Simulation&Reflective_TakrimNoorHamim.pkt
├── BIT2384_Sep2026_Simulation&Reflective_TakrimNoorHamim.pdf
└── images/
```

Open the `.pkt` file in Cisco Packet Tracer to run the lab.

## Author
**Takrim Noor Hamim**, BIT (Hons), SEGi University. Coursework for BIT2384 Advanced Networking.
