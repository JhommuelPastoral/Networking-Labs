# HSRP + Multi-Area OSPF Network Design

A multi-layer enterprise network design built using **GNS3**, focusing on network redundancy, high availability, dynamic routing, VLAN segmentation, and gateway load balancing.

This project demonstrates how multiple network layers can work together to provide a scalable and fault-tolerant enterprise network infrastructure.

## Network Topology

![HSRP and OSPF Network Topology](hsrpOSPF.png)

## Project Overview

The network is designed around a hierarchical architecture consisting of:

- **Edge Layer** – Connects the internal network to two ISP providers (GLOBE and PLDT).
- **Core Layer** – Provides redundant connectivity between the edge and distribution layers.
- **Distribution Layer** – Handles Layer 3 routing and connects different OSPF areas.
- **Aggregation Layer** – Provides gateway redundancy through HSRP and spanning-tree optimization.
- **Access Layer** – Connects end devices and provides VLAN-based network segmentation.

The topology uses multiple OSPF areas to organize the network into manageable routing domains while maintaining connectivity through the OSPF backbone.

## Technologies Implemented

| Technology | Purpose |
|---|---|
| Multi-Area OSPF | Dynamic routing between different network areas |
| HSRP | Default gateway redundancy |
| STP | Prevents Layer 2 switching loops |
| VLAN | Network segmentation |
| Inter-VLAN Routing | Communication between different VLANs |
| Redundant Links | Provides alternative network paths |
| Dual ISP Connectivity | Provides multiple external connectivity paths |

## OSPF Network Design

The network is divided into three OSPF areas:

- **Area 0** – Backbone area connecting the routing infrastructure.
- **Area 1** – Supports the first group of aggregation and access switches.
- **Area 2** – Supports the second group of aggregation and access switches.

ABR routers connect the non-backbone areas to the OSPF backbone, allowing routing information to be exchanged between different areas.

## VLAN Segmentation

The access layer is divided into VLANs based on departments.

### Area 1

**ASW-1**

| VLAN | Department |
|---|---|
| 10 | Engineering |
| 20 | Sales |
| 30 | Marketing |

**ASW-2**

| VLAN | Department |
|---|---|
| 40 | IT |
| 50 | HR |
| 60 | Guest |

**ASW-3**

| VLAN | Department |
|---|---|
| 70 | Finance |
| 80 | Operations |
| 90 | Executive |

**ASW-4**

| VLAN | Department |
|---|---|
| 100 | Servers |
| 110 | Voice |
| 120 | Security |

### Area 2

**ASW-5**

| VLAN | Department |
|---|---|
| 130 | Research & Development |
| 140 | Customer Support |
| 150 | Compliance |

**ASW-6**

| VLAN | Department |
|---|---|
| 160 | Legal |
| 170 | Accounting |
| 180 | Procurement |

**ASW-7**

| VLAN | Department |
|---|---|
| 190 | Logistics |
| 200 | Manufacturing |
| 210 | Quality Assurance |

**ASW-8**

| VLAN | Department |
|---|---|
| 220 | Administration |
| 230 | Business Development |
| 240 | Public Relations |

## HSRP and STP Load Balancing

HSRP provides gateway redundancy, while STP determines the active Layer 2 forwarding paths.

Instead of using only one aggregation switch as the primary for every VLAN, the design distributes the primary roles between two aggregation switches.

### Area 1

| VLANs | Primary | Secondary |
|---|---|---|
| 10, 30, 50 | AGG-SW1 | AGG-SW2 |
| 20, 40, 60 | AGG-SW2 | AGG-SW1 |

### Area 1 – Second Aggregation Pair

| VLANs | Primary | Secondary |
|---|---|---|
| 70, 90, 110 | AGG-SW3 | AGG-SW4 |
| 80, 100, 120 | AGG-SW4 | AGG-SW3 |

### Area 2

| VLANs | Primary | Secondary |
|---|---|---|
| 130, 150, 170 | AGG-SW5 | AGG-SW6 |
| 140, 160, 180 | AGG-SW6 | AGG-SW5 |
| 190, 210, 230 | AGG-SW7 | AGG-SW8 |
| 200, 220, 240 | AGG-SW8 | AGG-SW7 |

This approach distributes gateway responsibilities and Layer 2 forwarding paths across the aggregation switches instead of relying on a single primary switch.

## Network Redundancy

The topology incorporates multiple redundancy mechanisms:

- Two ISP connections for external network connectivity.
- Redundant core switches.
- Multiple paths between distribution and aggregation layers.
- Redundant aggregation switches.
- HSRP for default gateway failover.
- STP for loop prevention and Layer 2 path selection.
- Multiple OSPF paths for dynamic routing.

These mechanisms are designed to reduce single points of failure and improve network availability.

## Project Objectives

The main objectives of this project are:

1. Design a hierarchical enterprise network architecture.
2. Implement Multi-Area OSPF for scalable dynamic routing.
3. Configure HSRP for default gateway redundancy.
4. Implement STP to prevent switching loops.
5. Distribute gateway and forwarding responsibilities across aggregation switches.
6. Implement VLAN segmentation for different departments.
7. Understand how redundant network paths behave during link or device failures.
8. Build a network that is easier to troubleshoot, maintain, and expand.

## Tools Used

- **GNS3** – Network simulation and topology design.
- **Cisco IOS / IOSvL2 / IOU** – Router and switch configurations.
- **VPCS** – End-device simulation.

## Repository Structure

```text
HRSP-OSPF/
├── hsrpOSPF.png
├── HSRP.gns3
└── README.md
```

## Learning Outcomes

This project provides practical experience in enterprise network design, particularly in understanding how dynamic routing, gateway redundancy, spanning tree, and VLAN segmentation work together.

It also demonstrates the importance of designing redundant network paths and distributing traffic responsibilities across multiple network devices.

---

**Project Type:** Enterprise Network Design  
**Platform:** GNS3  
**Routing Protocol:** OSPF  
**Redundancy:** HSRP + STP  
**Architecture:** Hierarchical Network Design
