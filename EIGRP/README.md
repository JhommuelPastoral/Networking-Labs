# Enterprise EIGRP Network Labs

![EIGRP Network Topology](Screenshot%202026-11-20%20112339.png)

## Project Overview

This project contains hands-on labs focused on **EIGRP (Enhanced Interior Gateway Routing Protocol)** using GNS3 and Cisco IOS.

The objective is to understand how EIGRP establishes neighbor relationships, exchanges routing information, calculates the best paths, and maintains routing stability in a network environment.

Through practical configuration and troubleshooting, this lab explores EIGRP operations, route selection, metric calculations, and network convergence.

## Topics Covered

### 1. EIGRP Fundamentals
- EIGRP Autonomous System (AS)
- Router ID
- EIGRP Network Statements
- Neighbor Discovery
- Hello and Hold Timers
- EIGRP Protocol Operations

### 2. EIGRP Neighbor Relationships
- Neighbor Adjacencies
- Hello Packets
- Hold Time
- Neighbor Table
- Adjacency Troubleshooting

### 3. EIGRP Tables
- Neighbor Table
- Topology Table
- Routing Table
- Successor Routes
- Feasible Successors

### 4. EIGRP Metric Calculation
- Bandwidth
- Delay
- Reliability
- Load
- K-Values
- Composite Metric

### 5. EIGRP Path Selection
- Successor
- Feasible Successor
- Feasibility Condition
- Feasible Distance (FD)
- Reported Distance (RD)
- Unequal-Cost Load Balancing
- Variance Command

### 6. EIGRP Route Advertisement
- Internal Routes
- External Routes
- Route Redistribution
- Default Route Advertisement
- Route Filtering
- Route Summarization

### 7. EIGRP Optimization
- Automatic Summarization
- Manual Route Summarization
- Passive Interfaces
- Load Balancing
- Stub Routing
- EIGRP Convergence

### 8. EIGRP Troubleshooting
- Neighbor Adjacency Issues
- AS Number Mismatches
- K-Value Mismatches
- Missing Routes
- Metric Calculation Issues
- Routing Loop Prevention

## Verification Commands

```cisco
show ip eigrp neighbors
show ip eigrp topology
show ip eigrp topology all-links
show ip route eigrp
show ip protocols
show ip eigrp interfaces
show running-config
```

## Lab Environment

- GNS3
- Cisco IOS
- VPCS

## Learning Objectives

1. Understand how EIGRP discovers neighboring routers.
2. Analyze how EIGRP maintains its topology table.
3. Understand the DUAL algorithm.
4. Identify successors and feasible successors.
5. Calculate and compare EIGRP metrics.
6. Configure route summarization and redistribution.
7. Implement unequal-cost load balancing.
8. Troubleshoot EIGRP routing issues.

---

**Status:** Ongoing Learning & Hands-on Practice

**Author:** Jhommuel Pastoral

*Configure. Analyze. Troubleshoot. Understand.*
