# Enterprise Network – OSPF Configuration (Cisco Packet Tracer)

## Overview

This project demonstrates an enterprise network infrastructure designed using **Cisco Packet Tracer**. It focuses on Open Shortest Path First (OSPF) routing, network segmentation, hierarchical network architecture, and redundant network connections.

The topology simulates an enterprise environment with multiple network layers, ISP connections, routing devices, switches, and end-user devices.

## Network Topology

![Enterprise OSPF Network Topology](./OSPF-Config.png)

### Network Architecture

| Layer | Devices | Purpose |
|---|---|---|
| WAN / ISP | Globe, PLDT | External network connectivity |
| Edge | Router2 | ISP-facing routing |
| Core | CORE-SW1, CORE-SW2 | High-speed network backbone |
| Distribution | DSW1, DSW2 | Network distribution and routing |
| Routing | ASBR1–ASBR4 | Routing between network segments and external domains |
| Aggregation | AGG-SW1–AGG-SW6 | Aggregation of access-layer connections |
| Access | ASW1–ASW6 | End-device connectivity |

## Network Design

### 1. Dual ISP Connectivity
The topology includes two ISP connections:
- Globe
- PLDT

These provide separate external connectivity paths for the enterprise network.

### 2. Redundant Core Infrastructure
Two core switches provide multiple connections toward the distribution layer and the network edge.

### 3. Distribution and Routing
The distribution layer connects to multiple routing devices (ASBR1–ASBR4), providing multiple paths throughout the network.

### 4. Aggregation and Access
Six aggregation switches connect to six access switches, providing connectivity for end-user devices, including PCs, printers, and wireless clients.

### 5. EtherChannel
The topology includes multiple EtherChannel connections to combine physical links into logical interfaces, improving available bandwidth and link redundancy.

## Technologies and Concepts

- Open Shortest Path First (OSPF)
- Hierarchical Network Design
- Dual ISP Architecture
- Layer 2 and Layer 3 Switching
- EtherChannel
- Network Redundancy
- Point-to-Point Network Links
- Enterprise Network Segmentation
- Cisco IOS Configuration

## Verification Commands

The following Cisco IOS commands can be used to inspect and troubleshoot the OSPF implementation.

| Command | Purpose |
|---|---|
| `show ip ospf neighbor` | Verify OSPF neighbor relationships |
| `show ip ospf interface brief` | Inspect OSPF-enabled interfaces |
| `show ip ospf database` | Inspect the OSPF LSDB |
| `show ip route ospf` | Display OSPF-learned routes |
| `show ip protocols` | Verify routing protocol configuration |
| `show ip route` | Inspect the routing table |
| `show etherchannel summary` | Verify EtherChannel status |

## Project Files

```text
OSPF-Packet Tracer/
├── README.md
├── OSPF-Config.png
└── OSPF-CONFIG.pkt
```

## Learning Objectives

- Understand OSPF routing in an enterprise network.
- Explore hierarchical network architecture.
- Understand the importance of redundant network connections.
- Practice Cisco IOS routing and switching configurations.
- Troubleshoot OSPF neighbor relationships and route propagation.
- Understand how multiple network devices work together in an enterprise environment.

## Tools

- Cisco Packet Tracer

---

**Author:** Jhommuel Pastoral

**Repository:** [Networking-Labs](https://github.com/JhommuelPastoral/Networking-Labs)

*This project is part of my continuous learning journey in computer networking, routing, switching, and enterprise network infrastructure.*
