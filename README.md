# Enterprise Network Infrastructure Project

## Overview

This project demonstrates a complete enterprise network infrastructure implementation using Cisco Packet Tracer. The network simulates a realistic corporate environment with multiple departments, implementing advanced networking concepts including VLAN segmentation, inter-VLAN routing, DHCP/DNS services, dynamic routing protocols, and comprehensive security policies.

## Project Objectives

- Design and implement a scalable enterprise network architecture
- Demonstrate proficiency in VLAN configuration and network segmentation
- Implement inter-VLAN routing using Layer 3 switches
- Configure DHCP and DNS services for automatic network management
- Apply security policies using Access Control Lists (ACLs)
- Implement both static and dynamic routing protocols
- Validate network connectivity and security policies

## Network Architecture

### Topology Overview

The network consists of:
- **Core Layer**: Layer 3 switch for routing and inter-VLAN communication
- **Distribution Layer**: Access switches for departmental connectivity
- **Access Layer**: End-user devices and servers
- **Services Layer**: DHCP, DNS, and application servers

### Department Segmentation

1. **Administration VLAN 10** - Management and administrative staff
2. **Engineering VLAN 20** - Development and engineering teams
3. **Human Resources VLAN 30** - HR department with restricted access
4. **Guest Network VLAN 99** - Temporary visitor access with internet-only access

## IP Addressing Scheme

### VLAN Subnets

| VLAN | Department | Network | Gateway | DHCP Range |
|------|------------|---------|---------|------------|
| 10   | Administration | 192.168.10.0/24 | 192.168.10.1 | 192.168.10.100-192.168.10.200 |
| 20   | Engineering | 192.168.20.0/24 | 192.168.20.1 | 192.168.20.100-192.168.20.200 |
| 30   | Human Resources | 192.168.30.0/24 | 192.168.30.1 | 192.168.30.100-192.168.30.200 |
| 99   | Guest Network | 192.168.99.0/24 | 192.168.99.1 | 192.168.99.100-192.168.99.200 |

### Infrastructure Addresses

| Device | Interface | IP Address | Purpose |
|--------|-----------|-------------|---------|
| Core Switch | VLAN 10 | 192.168.10.1 | Administration Gateway |
| Core Switch | VLAN 20 | 192.168.20.1 | Engineering Gateway |
| Core Switch | VLAN 30 | 192.168.30.1 | HR Gateway |
| Core Switch | VLAN 99 | 192.168.99.1 | Guest Gateway |
| DHCP Server | Static | 192.168.10.10 | DHCP Service |
| DNS Server | Static | 192.168.10.20 | DNS Service |
| Router | G0/0 | 203.0.113.1 | Internet Connection |

## Key Features Implemented

### 1. Network Segmentation
- **VLAN Configuration**: Each department isolated in separate VLANs
- **Access Control**: Port security and VLAN assignment
- **Broadcast Domain Separation**: Reduced network traffic and improved security

### 2. Inter-VLAN Routing
- **Layer 3 Switch**: Core switch handles routing between VLANs
- **SVI Configuration**: Switched Virtual Interfaces for each VLAN
- **Routing Protocols**: OSPF for dynamic routing with static routes for internet

### 3. Network Services
- **DHCP Server**: Automatic IP address assignment for all VLANs
- **DNS Server**: Internal domain resolution and internet DNS forwarding
- **Redundancy**: Multiple service availability

### 4. Security Implementation
- **Access Control Lists**: Restrict inter-VLAN communication
- **Port Security**: MAC address filtering on access ports
- **Guest Isolation**: Limited internet access for guest network

### 5. Dynamic Routing
- **OSPF Protocol**: Efficient routing within the enterprise network
- **Static Routes**: Default route to internet gateway
- **Route Redistribution**: Integration of static and dynamic routes

## Project Structure

```
Enterprise-Network/
├── README.md                    # This file
├── network-topology.png         # Network diagram
├── configuration/
│   ├── core-switch-config.txt   # Core switch configuration
│   ├── access-switch-config.txt  # Access switch configuration
│   ├── router-config.txt        # Edge router configuration
│   └── dhcp-dns-config.txt      # Server configurations
├── documentation/
│   ├── vlan-design.md           # VLAN implementation details
│   ├── routing-protocol.md      # Routing configuration
│   ├── security-policy.md       # ACL and security rules
│   └── testing-verification.md  # Test procedures
└── packet-tracer/
    └── enterprise-network.pkt   # Packet Tracer file
```

## Skills Demonstrated

### Technical Skills
- **Network Design**: Enterprise-grade topology planning
- **VLAN Implementation**: Network segmentation and broadcast control
- **Routing Protocols**: OSPF configuration and static routing
- **Network Services**: DHCP and DNS server deployment
- **Security**: ACL implementation and access control
- **Troubleshooting**: Network connectivity verification

### System Engineering Competencies
- **Architecture Planning**: Scalable and maintainable network design
- **Integration**: Multiple technologies working cohesively
- **Security Best Practices**: Defense-in-depth security model
- **Documentation**: Comprehensive technical documentation
- **Testing**: Systematic verification procedures

## Implementation Notes

This project was designed and implemented using:
- **Cisco Packet Tracer 8.0+**
- **Cisco IOS commands**
- **Industry-standard networking practices**
- **Real-world enterprise scenarios**

## Future Enhancements

- **High Availability**: HSRP/VRRP for gateway redundancy
- **Wireless Integration**: WLAN controller and access points
- **VPN Connectivity**: Remote access and site-to-site VPNs
- **Network Monitoring**: SNMP and syslog configuration
- **Quality of Service**: Traffic prioritization for critical applications

---

**Author**: Computer Engineering Student  
**Target Role**: System Engineer / System Integration  
**Technologies**: Cisco IOS, VLAN, OSPF, DHCP, DNS, ACL, Packet Tracer
