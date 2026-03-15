# VLAN Configuration Design

## Overview

VLAN (Virtual Local Area Network) implementation provides network segmentation, security enhancement, and broadcast domain optimization. This document details the VLAN configuration strategy for the enterprise network.

## VLAN Implementation Strategy

### VLAN Design Principles

1. **Departmental Segmentation**: Each department in separate VLAN for security
2. **Functional Grouping**: Similar devices grouped together
3. **Broadcast Control**: Reduce broadcast traffic across the network
4. **Security Isolation**: Implement access control between VLANs
5. **Scalability**: Allow for future VLAN additions

### VLAN Database

| VLAN ID | Name | Department | Purpose | IP Subnet | Gateway |
|---------|------|------------|---------|-----------|---------|
| 10 | ADMIN | Administration | Management staff | 192.168.10.0/24 | 192.168.10.1 |
| 20 | ENGINEERING | Engineering | Development teams | 192.168.20.0/24 | 192.168.20.1 |
| 30 | HR | Human Resources | HR personnel | 192.168.30.0/24 | 192.168.30.1 |
| 99 | GUEST | Guest Network | Visitor access | 192.168.99.0/24 | 192.168.99.1 |
| 100 | MGMT | Management | Network infrastructure | 192.168.100.0/24 | 192.168.100.1 |
| 999 | NATIVE | Native | Native VLAN for trunking | - | - |

## Core Switch VLAN Configuration

### VLAN Creation and Naming

```cisco
! Enter global configuration mode
configure terminal

! Create VLANs
vlan 10
 name ADMIN
 description Administration Department
exit

vlan 20
 name ENGINEERING
 description Engineering Department
exit

vlan 30
 name HR
 description Human Resources Department
exit

vlan 99
 name GUEST
 description Guest Network Access
exit

vlan 100
 name MGMT
 description Network Management
exit

vlan 999
 name NATIVE
 description Native VLAN for Trunk Links
exit
```

### Switched Virtual Interfaces (SVI) Configuration

```cisco
! Configure SVI for each VLAN
interface Vlan10
 description Administration Gateway
 ip address 192.168.10.1 255.255.255.0
 ip helper-address 192.168.10.10
 no shutdown
exit

interface Vlan20
 description Engineering Gateway
 ip address 192.168.20.1 255.255.255.0
 ip helper-address 192.168.10.10
 no shutdown
exit

interface Vlan30
 description HR Gateway
 ip address 192.168.30.1 255.255.255.0
 ip helper-address 192.168.10.10
 no shutdown
exit

interface Vlan99
 description Guest Gateway
 ip address 192.168.99.1 255.255.255.0
 ip helper-address 192.168.10.10
 no shutdown
exit

interface Vlan100
 description Management Gateway
 ip address 192.168.100.1 255.255.255.0
 no shutdown
exit
```

## Access Switch Configuration

### Administration Access Switch (Switch1)

```cisco
! Create VLANs on access switch
configure terminal

vlan 10
 name ADMIN
exit

vlan 999
 name NATIVE
exit

! Configure uplink to core switch
interface GigabitEthernet0/1
 description Uplink to Core Switch
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,999
 spanning-tree portfast trunk
exit

! Configure access ports for admin workstations
interface range FastEthernet0/1-22
 description Admin Workstations
 switchport mode access
 switchport access vlan 10
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
 spanning-tree portfast
exit
```

### Engineering Access Switch (Switch2)

```cisco
! Create VLANs on access switch
configure terminal

vlan 20
 name ENGINEERING
exit

vlan 999
 name NATIVE
exit

! Configure uplink to core switch
interface GigabitEthernet0/1
 description Uplink to Core Switch
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 20,999
 spanning-tree portfast trunk
exit

! Configure access ports for engineering workstations
interface range FastEthernet0/1-22
 description Engineering Workstations
 switchport mode access
 switchport access vlan 20
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
 spanning-tree portfast
exit
```

### HR Access Switch (Switch3)

```cisco
! Create VLANs on access switch
configure terminal

vlan 30
 name HR
exit

vlan 999
 name NATIVE
exit

! Configure uplink to core switch
interface GigabitEthernet0/1
 description Uplink to Core Switch
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 30,999
 spanning-tree portfast trunk
exit

! Configure access ports for HR workstations
interface range FastEthernet0/1-22
 description HR Workstations
 switchport mode access
 switchport access vlan 30
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
 spanning-tree portfast
exit
```

### Guest Access Switch (Switch4)

```cisco
! Create VLANs on access switch
configure terminal

vlan 99
 name GUEST
exit

vlan 999
 name NATIVE
exit

! Configure uplink to core switch
interface GigabitEthernet0/1
 description Uplink to Core Switch
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 99,999
 spanning-tree portfast trunk
exit

! Configure access ports for guest devices
interface range FastEthernet0/1-22
 description Guest Devices
 switchport mode access
 switchport access vlan 99
 switchport port-security
 switchport port-security maximum 1
 switchport port-security violation shutdown
 spanning-tree portfast
exit
```

## Trunk Configuration

### Core Switch Trunk Ports

```cisco
! Trunk to Administration Switch
interface GigabitEthernet0/2
 description Uplink to Administration Switch
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,999
 spanning-tree portfast trunk
exit

! Trunk to Engineering Switch
interface GigabitEthernet0/3
 description Uplink to Engineering Switch
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 20,999
 spanning-tree portfast trunk
exit

! Trunk to HR Switch
interface GigabitEthernet0/4
 description Uplink to HR Switch
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 30,999
 spanning-tree portfast trunk
exit

! Trunk to Guest Switch
interface GigabitEthernet0/5
 description Uplink to Guest Switch
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 99,999
 spanning-tree portfast trunk
exit

! Trunk to Router
interface GigabitEthernet0/1
 description Uplink to Edge Router
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,99,100,999
 spanning-tree portfast trunk
exit
```

## VLAN Trunking Protocol (VTP) Configuration

### VTP Server Configuration (Core Switch)

```cisco
! Configure VTP
vtp version 2
vtp mode server
vtp domain ENTERPRISE
vtp password cisco123
vtp pruning
```

### VTP Client Configuration (Access Switches)

```cisco
! Configure VTP on access switches
vtp version 2
vtp mode client
vtp domain ENTERPRISE
vtp password cisco123
```

## Port Security Implementation

### Access Port Security Features

1. **MAC Address Limiting**: Maximum 2 MAC addresses per port
2. **Sticky MAC**: Dynamically learned MAC addresses become static
3. **Violation Mode**: Shutdown port on security violation
4. **Aging**: MAC addresses age out after inactivity

### Advanced Port Security Configuration

```cisco
! Configure port security with aging
interface range FastEthernet0/1-22
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
 switchport port-security aging time 120
 switchport port-security aging type inactivity
exit

! Configure errdisable recovery
errdisable recovery cause psecure-violation
errdisable recovery interval 300
```

## VLAN Access Control Lists

### VLAN-based ACLs Implementation

```cisco
! Create ACLs for inter-VLAN communication control
ip access-list extended ADMIN_TO_ENGINEERING
 permit ip 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255
 deny ip any any
exit

ip access-list extended ADMIN_TO_HR
 permit ip 192.168.10.0 0.0.0.255 192.168.30.0 0.0.0.255
 deny ip any any
exit

ip access-list extended GUEST_RESTRICTED
 deny ip 192.168.99.0 0.0.0.255 192.168.10.0 0.0.0.255
 deny ip 192.168.99.0 0.0.0.255 192.168.20.0 0.0.0.255
 deny ip 192.168.99.0 0.0.0.255 192.168.30.0 0.0.0.255
 permit ip any any
exit

! Apply ACLs to VLAN interfaces
interface Vlan99
 ip access-group GUEST_RESTRICTED in
exit
```

## Voice VLAN Configuration (Future Enhancement)

```cisco
! Create Voice VLAN
vlan 50
 name VOICE
 description VoIP Phones
exit

! Configure voice VLAN on access ports
interface range FastEthernet0/1-22
 switchport voice vlan 50
 ml qos trust cos
exit
```

## VLAN Monitoring and Troubleshooting

### Verification Commands

```bash
# Show VLAN database
show vlan brief

# Show VLAN interfaces
show ip interface brief | include Vlan

# Show trunk status
show interfaces trunk

# Show VTP status
show vtp status

# Show port security
show port-security

# Show MAC address table
show mac address-table

# Show spanning tree
show spanning-tree vlan 10
```

### Common Troubleshooting Commands

```bash
# Check VLAN membership
show vlan id 10

# Verify trunk encapsulation
show interfaces gigabitEthernet 0/2 switchport

# Check VTP pruning
show vtp pruning

# Debug VLAN changes
debug vlan events
```

## Best Practices Implemented

1. **Native VLAN Security**: Use dedicated VLAN 999 for native VLAN
2. **Trunk Security**: Explicitly allow only required VLANs on trunks
3. **Port Security**: Implement MAC address limiting and sticky learning
4. **VTP Security**: Use VTP password and pruning
5. **Documentation**: Clear interface descriptions and VLAN names
6. **Spanning Tree**: Configure PortFast on access ports
7. **ACL Placement**: Apply ACLs at VLAN interface level

This VLAN configuration provides a secure, scalable, and manageable network segmentation strategy suitable for enterprise deployment.
