# Enterprise Multi-Area OSPF Network

![Enterprise Multi-Area OSPF Topology](1test.png)

## Project Overview

This project is an enterprise network simulation built using **GNS3 and Cisco IOS**. It focuses on implementing a multi-area OSPF architecture with redundant network connections, hierarchical switching, multiple VLANs, and dual ISP connectivity.

The topology demonstrates how OSPF operates in a scalable enterprise environment, particularly how Area Border Routers (ABRs) connect different OSPF areas and facilitate inter-area routing.

## Network Architecture

The network is divided into three OSPF areas:

| OSPF Area | Description |
|---|---|
| Area 0 | Backbone Area |
| Area 1 | First Non-Backbone Area |
| Area 2 | Second Non-Backbone Area |

### Network Components

- 2 ISP Routers – GLOBE and PLDT
- 1 Edge Router
- 2 Core Switches
- 2 Distribution Switches
- 2 Area Border Routers (ABRs)
- 4 Aggregation Switches
- 4 Access Switches
- 12 VPCS Clients

## OSPF Implementation

### Area 0 – Backbone Area
Connects the core network and provides the central routing infrastructure between different OSPF areas.

### Area 1 – Non-Backbone Area
Connected through ABR1, containing AGG-SW1, AGG-SW2, ASW1, ASW2, and their connected clients.

### Area 2 – Non-Backbone Area
Connected through ABR2, containing AGG-SW3, AGG-SW4, ASW3, ASW4, and their connected clients.

## VLAN Configuration

| VLAN | Department |
|---|---|
| 10 | Engineering |
| 20 | Sales |
| 30 | Finance |
| 40 | Guests |
| 50 | HR |
| 60 | IT |
| 70 | Accounting |
| 80 | Server |
| 90 | Marketing |
| 100 | Management |
| 110 | Support |
| 120 | Research |

## Technologies and Concepts

- Multi-Area OSPF
- OSPF Neighbor Adjacencies
- Backbone and Non-Backbone Areas
- Area Border Routers (ABRs)
- Link-State Database (LSDB)
- Link-State Advertisements (LSAs)
- SPF Algorithm
- Inter-Area Routing
- Route Summarization
- VLANs and Inter-VLAN Routing
- Network Redundancy
- Dual ISP Connectivity
- Network Troubleshooting

## Verification Commands

```cisco
show ip ospf
show ip ospf neighbor
show ip ospf database
show ip ospf interface brief
show ip route ospf
show ip protocols
```

## Project Objectives

1. Build a hierarchical enterprise network topology.
2. Understand OSPF multi-area architecture.
3. Configure Area Border Routers.
4. Understand inter-area route advertisement.
5. Explore OSPF neighbor relationships and LSDB synchronization.
6. Implement VLAN segmentation.
7. Practice network redundancy and troubleshooting.

## Lab Environment

- GNS3
- Cisco IOS
- VPCS

---

**Author:** Jhommuel Pastoral

**Status:** Ongoing Configuration and Testing

*Configure. Verify. Troubleshoot. Understand.*
