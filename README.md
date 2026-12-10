# Ex.No.11---Network-Design-and-Topology-Creation-Case-Study



# Campus LAN Network Design and Simulation | Cisco Packet Tracer

A three-router enterprise campus network designed and simulated using **Cisco Packet Tracer**. The project demonstrates VLAN segmentation, inter-VLAN routing, DHCP, OSPF dynamic routing, IPv4 subnetting, and end-to-end connectivity verification.

## Project Overview

This project implements a campus enterprise network connecting administration, faculty, students, and server resources through a centralized switching infrastructure.

The network uses a hierarchical design with a central CORE switch, five access switches, and three interconnected routers.

### Network Topology

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/a2024056-7fb4-4070-8c4d-a1ba7935b2de" />


### Network Components

| Device | Quantity |
|---|---:|
| Routers | 3 |
| Switches | 6 |
| PCs | 18 |
| Servers | 2 |
| Network Printers | 1 |
| **Total Nodes** | **30** |

## Network Architecture

The network consists of three interconnected routers:

- **Router0:** Main campus router responsible for inter-VLAN routing and DHCP services.
- **Router1:** Intermediate router connecting the campus router to the remote router.
- **Router2:** Remote router used to demonstrate end-to-end routed connectivity.

The CORE switch connects Router0 and the access switches through trunk links.

### VLAN Segmentation

Four VLANs are implemented to separate the campus departments and server infrastructure.

| VLAN ID | VLAN Name | Network | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| 10 | ADMIN | 192.168.10.0/27 | 255.255.255.224 | 192.168.10.1 |
| 20 | FACULTY | 192.168.20.0/27 | 255.255.255.224 | 192.168.20.1 |
| 30 | STUDENTS | 192.168.30.0/27 | 255.255.255.224 | 192.168.30.1 |
| 40 | SERVERS | 192.168.40.0/28 | 255.255.255.240 | 192.168.40.1 |

### Router-to-Router Addressing

| Connection | Network | Router Interface | IP Address |
|---|---|---|---|
| Router0 – Router1 | 10.0.0.0/30 | Router0 | 10.0.0.1 |
| Router0 – Router1 | 10.0.0.0/30 | Router1 | 10.0.0.2 |
| Router1 – Router2 | 10.0.0.4/30 | Router1 | 10.0.0.5 |
| Router1 – Router2 | 10.0.0.4/30 | Router2 | 10.0.0.6 |

## Technologies and Concepts Used

- Cisco Packet Tracer
- IPv4 Addressing and Subnetting
- Virtual LANs (VLANs)
- IEEE 802.1Q Trunking
- Router-on-a-Stick Inter-VLAN Routing
- Dynamic Host Configuration Protocol (DHCP)
- Open Shortest Path First (OSPF)
- Static IP addressing for infrastructure devices
- Network Connectivity Testing

## Configuration Details

### 1. VLAN Configuration

The following VLANs are created on the switching infrastructure:

```cisco
configure terminal

vlan 10
 name ADMIN
exit

vlan 20
 name FACULTY
exit

vlan 30
 name STUDENTS
exit

vlan 40
 name SERVERS
exit

end
```

### 2. Trunk Configuration

Trunk links are configured between the CORE switch, access switches, and Router0.

```cisco
configure terminal

interface gigabitEthernet 0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40
 no shutdown

end
```

### 3. Inter-VLAN Routing

Router0 uses 802.1Q subinterfaces to route traffic between VLANs.

```cisco
configure terminal

interface gigabitEthernet 0/0/0
 no shutdown
exit

interface gigabitEthernet 0/0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.224
exit

interface gigabitEthernet 0/0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.224
exit

interface gigabitEthernet 0/0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.224
exit

interface gigabitEthernet 0/0/0.40
 encapsulation dot1Q 40
 ip address 192.168.40.1 255.255.255.240
exit

end
```

### 4. DHCP Configuration

Router0 provides dynamic IP address allocation for the four VLANs.

```cisco
configure terminal

ip dhcp excluded-address 192.168.10.1 192.168.10.10
ip dhcp excluded-address 192.168.20.1 192.168.20.10
ip dhcp excluded-address 192.168.30.1 192.168.30.10
ip dhcp excluded-address 192.168.40.1 192.168.40.4

ip dhcp pool ADMIN
 network 192.168.10.0 255.255.255.224
 default-router 192.168.10.1
 dns-server 8.8.8.8
exit

ip dhcp pool FACULTY
 network 192.168.20.0 255.255.255.224
 default-router 192.168.20.1
 dns-server 8.8.8.8
exit

ip dhcp pool STUDENTS
 network 192.168.30.0 255.255.255.224
 default-router 192.168.30.1
 dns-server 8.8.8.8
exit

ip dhcp pool SERVERS
 network 192.168.40.0 255.255.255.240
 default-router 192.168.40.1
 dns-server 8.8.8.8
exit

end
```

### 5. OSPF Dynamic Routing

OSPF process 1 is configured in Area 0 to exchange routing information between the three routers.

**Router0**

```cisco
router ospf 1
 network 10.0.0.0 0.0.0.3 area 0
 network 192.168.10.0 0.0.0.31 area 0
 network 192.168.20.0 0.0.0.31 area 0
 network 192.168.30.0 0.0.0.31 area 0
 network 192.168.40.0 0.0.0.15 area 0
```

**Router1**

```cisco
router ospf 1
 network 10.0.0.0 0.0.0.3 area 0
 network 10.0.0.4 0.0.0.3 area 0
```

**Router2**

```cisco
router ospf 1
 network 10.0.0.4 0.0.0.3 area 0
```

## Connectivity Verification

The network was tested using Cisco IOS verification commands and ICMP ping tests.

### Verification Commands

```cisco
show ip interface brief
show ip route
show ip ospf neighbor
show ip dhcp binding
show ip dhcp pool
show vlan brief
show interfaces trunk
```

### Recorded Test Results

| Verification | Result |
|---|---|
| Router0 VLAN subinterfaces | Up/Up |
| DHCP address allocation | 18 PC leases recorded |
| CORE switch trunk links | Trunking |
| OSPF adjacency | FULL |
| Router1 routing table | Campus VLAN routes learned |
| Router2 routing table | Campus VLAN routes learned |
| Router2 to Router1 | Successful |
| Router2 to Router0 | Successful |
| Router2 to PC (192.168.10.11) | Successful |
| Router2 to Server0 (192.168.40.2) | Successful |
| PC0 to VLAN gateways | Successful |
| PC0 to Server0 | Successful after initial timeout |

### DHCP Allocation Summary

| VLAN | DHCP Leases |
|---|---:|
| ADMIN | 4 |
| FACULTY | 4 |
| STUDENTS | 10 |
| SERVERS | 0 |
| **Total** | **18** |

## Project Structure

```text
Campus-LAN-Network/
│
├── README.md
│
├── packet-tracer/
│   └── Lab1-Campus-LAN.pkt
│
├── screenshots/
│   ├── campus-lan-topology.png
│   ├── vlan-configuration.png
│   ├── dhcp-configuration.png
│   ├── ospf-neighbors.png
│   └── connectivity-tests.png
│
└── documentation/
    └── network-addressing-plan.pdf
```

## Learning Outcomes

Through this project, the following networking concepts were implemented and explored:

1. Enterprise campus network topology design.
2. IPv4 subnetting and network segmentation.
3. VLAN creation and trunk configuration.
4. Inter-VLAN routing using router-on-a-stick.
5. DHCP-based automatic IP address allocation.
6. OSPF dynamic routing between multiple routers.
7. End-to-end network connectivity verification.
8. Cisco IOS configuration and troubleshooting.

## Conclusion

This project demonstrates the design and simulation of a 30-node campus enterprise network using Cisco Packet Tracer.

By implementing VLAN segmentation, DHCP, router-on-a-stick inter-VLAN routing and OSPF, the network provides communication between multiple departments and centralized server resources.

The project helped strengthen practical understanding of enterprise LAN architecture, IPv4 subnetting, routing protocols, switching technologies and network troubleshooting.

---

**Project:** Campus LAN Network Design and Simulation  
**Course:** Cisco Networking Certification – CCNA Practical Labs  
**Student:** MONISH P  
**Register Number:** 212225060168  
**Tool:** Cisco Packet Tracer
