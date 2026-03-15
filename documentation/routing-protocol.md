# Routing Configuration and Protocol Implementation

## Overview

This document details the routing configuration for the enterprise network, including inter-VLAN routing, dynamic routing protocols, and static routing for internet connectivity. The routing design ensures efficient packet forwarding while maintaining security and scalability.

## Routing Architecture

### Routing Components

1. **Layer 3 Switch (Core)**: Inter-VLAN routing and OSPF routing
2. **Edge Router**: Internet connectivity and NAT
3. **Routing Protocols**: OSPF for internal routing, static routes for internet
4. **Redundancy**: Default route floating for backup paths

### Routing Table Design

```
Core Switch Routing Table:
- 192.168.10.0/24 -> Vlan10 (directly connected)
- 192.168.20.0/24 -> Vlan20 (directly connected)
- 192.168.30.0/24 -> Vlan30 (directly connected)
- 192.168.99.0/24 -> Vlan99 (directly connected)
- 192.168.100.0/24 -> Vlan100 (directly connected)
- 0.0.0.0/0 -> 192.168.100.2 (default route to router)
```

## Core Switch Routing Configuration

### IP Routing Enablement

```cisco
! Enable IP routing on Layer 3 switch
configure terminal
ip routing
```

### Switched Virtual Interface (SVI) Configuration

```cisco
! Configure SVI interfaces with IP addresses
interface Vlan10
 ip address 192.168.10.1 255.255.255.0
 ip helper-address 192.168.10.10
 no shutdown
exit

interface Vlan20
 ip address 192.168.20.1 255.255.255.0
 ip helper-address 192.168.10.10
 no shutdown
exit

interface Vlan30
 ip address 192.168.30.1 255.255.255.0
 ip helper-address 192.168.10.10
 no shutdown
exit

interface Vlan99
 ip address 192.168.99.1 255.255.255.0
 ip helper-address 192.168.10.10
 no shutdown
exit

interface Vlan100
 ip address 192.168.100.1 255.255.255.0
 no shutdown
exit
```

### Physical Interface Configuration

```cisco
! Configure interface to edge router
interface GigabitEthernet0/1
 description Connection to Edge Router
 no switchport
 ip address 192.168.100.1 255.255.255.252
 ip ospf 1 area 0
 no shutdown
exit
```

### Static Routing Configuration

```cisco
! Default route to internet via edge router
ip route 0.0.0.0 0.0.0.0 192.168.100.2
```

## OSPF Dynamic Routing Configuration

### OSPF Process Configuration (Core Switch)

```cisco
! Configure OSPF routing process
router ospf 1
 router-id 192.168.100.1
 log-adjacency-changes
 passive-interface default
 no passive-interface GigabitEthernet0/1
 network 192.168.100.0 0.0.0.3 area 0
 network 192.168.10.0 0.0.0.255 area 0
 network 192.168.20.0 0.0.0.255 area 0
 network 192.168.30.0 0.0.0.255 area 0
 network 192.168.99.0 0.0.0.255 area 0
 network 192.168.100.0 0.0.0.255 area 0
exit
```

### OSPF Interface Configuration

```cisco
! Configure OSPF on interfaces
interface GigabitEthernet0/1
 ip ospf 1 area 0
 ip ospf cost 10
 ip ospf hello-interval 10
 ip ospf dead-interval 40
 ip ospf priority 1
exit

interface Vlan10
 ip ospf 1 area 0
 ip ospf cost 1
exit

interface Vlan20
 ip ospf 1 area 0
 ip ospf cost 1
exit

interface Vlan30
 ip ospf 1 area 0
 ip ospf cost 1
exit

interface Vlan99
 ip ospf 1 area 0
 ip ospf cost 1
exit

interface Vlan100
 ip ospf 1 area 0
 ip ospf cost 1
exit
```

## Edge Router Configuration

### Interface Configuration

```cisco
! Configure interfaces
configure terminal

! Interface to Core Switch
interface GigabitEthernet0/0
 description Connection to Core Switch
 ip address 192.168.100.2 255.255.255.252
 ip ospf 1 area 0
 no shutdown
exit

! Interface to Internet
interface GigabitEthernet0/1
 description Internet Connection
 ip address 203.0.113.1 255.255.255.252
 ip nat outside
 no shutdown
exit
```

### OSPF Configuration (Edge Router)

```cisco
! Configure OSPF on edge router
router ospf 1
 router-id 203.0.113.1
 log-adjacency-changes
 passive-interface default
 no passive-interface GigabitEthernet0/0
 network 192.168.100.0 0.0.0.3 area 0
 default-information originate
exit
```

### Static Routing and NAT

```cisco
! Default route to ISP
ip route 0.0.0.0 0.0.0.0 203.0.113.2

! Configure NAT for internet access
access-list 100 permit ip 192.168.10.0 0.0.0.255 any
access-list 100 permit ip 192.168.20.0 0.0.0.255 any
access-list 100 permit ip 192.168.30.0 0.0.0.255 any
access-list 100 permit ip 192.168.99.0 0.0.0.255 any

! NAT overload (PAT) configuration
ip nat inside source list 100 interface GigabitEthernet0/1 overload

! Configure NAT inside interfaces
interface GigabitEthernet0/0
 ip nat inside
exit
```

## Advanced Routing Features

### Route Summarization

```cisco
! Configure route summarization on core switch
router ospf 1
 area 0 range 192.168.10.0 255.255.255.0
 area 0 range 192.168.20.0 255.255.255.0
 area 0 range 192.168.30.0 255.255.255.0
 area 0 range 192.168.99.0 255.255.255.0
 area 0 range 192.168.100.0 255.255.255.0
exit
```

### OSPF Authentication

```cisco
! Configure OSPF authentication
interface GigabitEthernet0/1
 ip ospf authentication
 ip ospf authentication-key cisco123
exit

router ospf 1
 area 0 authentication message-digest
exit

interface GigabitEthernet0/1
 ip ospf message-digest-key 1 md5 cisco123
exit
```

### OSPF Cost Configuration

```cisco
! Configure OSPF costs based on bandwidth
interface GigabitEthernet0/1
 bandwidth 1000000
 ip ospf cost 10
exit

interface Vlan10
 bandwidth 100000
 ip ospf cost 1
exit

interface Vlan20
 bandwidth 100000
 ip ospf cost 1
exit

interface Vlan30
 bandwidth 100000
 ip ospf cost 1
exit

interface Vlan99
 bandwidth 100000
 ip ospf cost 1
exit
```

## Floating Static Routes for Redundancy

### Backup Route Configuration

```cisco
! Configure floating static route for backup
ip route 0.0.0.0 0.0.0.0 192.168.100.2 200
```

### IP SLA Tracking

```cisco
! Configure IP SLA for tracking primary route
ip sla 1
 icmp-echo 8.8.8.8 source-ip 192.168.100.1
 frequency 5
 threshold 500
exit

ip sla schedule 1 life forever start-time now

! Track IP SLA
track 1 ip sla 1 reachability
 delay down 10 up 10

! Configure tracked static route
ip route 0.0.0.0 0.0.0.0 192.168.100.2 track 1
```

## Route Redistribution

### Static and OSPF Redistribution

```cisco
! On edge router - redistribute static routes into OSPF
router ospf 1
 redistribute static metric 10 metric-type 1 subnets
exit
```

## Routing Verification and Monitoring

### Show Commands

```bash
# Show routing table
show ip route

# Show OSPF neighbors
show ip ospf neighbor

# Show OSPF database
show ip ospf database

# Show OSPF interface information
show ip ospf interface

# Show IP route details
show ip route 192.168.10.0

# Show OSPF topology
show ip ospf topology

# Show route redistribution
show ip protocols
```

### Debug Commands

```bash
# Debug OSPF events
debug ip ospf events
debug ip ospf adj
debug ip ospf packets

# Debug routing updates
debug ip routing
debug ip packet
```

## Routing Policy Implementation

### Route Maps for Traffic Engineering

```cisco
! Configure route map for traffic engineering
route-map PREFER-ENGINEERING permit 10
 match ip address 101
 set ip next-hop 192.168.20.1
exit

! Access list for route map
access-list 101 permit ip 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255
```

### Policy-Based Routing

```cisco
! Configure policy-based routing
route-map GUEST-TRAFFIC permit 10
 match ip address GUEST-ACL
 set interface Null0
exit

! Apply policy-based routing to interface
interface Vlan99
 ip policy route-map GUEST-TRAFFIC
exit
```

## Performance Optimization

### OSPF Timers Optimization

```cisco
! Fast hello timers for quick convergence
interface GigabitEthernet0/1
 ip ospf hello-interval 5
 ip ospf dead-interval 20
 ip ospf retransmit-interval 5
exit
```

### SPF Calculation Optimization

```cisco
! Optimize SPF calculation
router ospf 1
 timers throttle spf 5 1000 10000
 timers throttle lsa 5 1000 10000
 auto-cost reference-bandwidth 10000
exit
```

## Security Considerations

### Routing Authentication

```cisco
! Enable OSPF authentication on all interfaces
router ospf 1
 area 0 authentication message-digest
exit

interface GigabitEthernet0/1
 ip ospf message-digest-key 1 md5 StrongPassword123
exit
```

### Route Filtering

```cisco
! Filter routes with prefix lists
ip prefix-list OSPF-IN seq 5 permit 192.168.0.0/16 le 24
ip prefix-list OSPF-IN seq 10 deny 0.0.0.0/0 le 32

router ospf 1
 distribute-list prefix OSPF-IN in
exit
```

## Troubleshooting Guide

### Common Routing Issues

1. **OSPF Neighbor Not Forming**:
   - Check IP connectivity
   - Verify OSPF authentication
   - Match hello/dead timers
   - Check area ID consistency

2. **Routes Not Propagating**:
   - Verify network statements
   - Check passive interface configuration
   - Verify ACL filtering
   - Check route redistribution

3. **Inter-VLAN Routing Failure**:
   - Verify SVI status
   - Check IP routing enablement
   - Verify ACL configuration
   - Check interface status

### Verification Steps

```bash
# 1. Verify interface status
show ip interface brief

# 2. Verify OSPF neighbors
show ip ospf neighbor

# 3. Verify routing table
show ip route

# 4. Verify connectivity
ping 192.168.10.1
traceroute 192.168.20.1

# 5. Verify NAT translation
show ip nat translations
```

This routing configuration provides robust, scalable, and secure routing for the enterprise network with fast convergence and redundancy capabilities.
