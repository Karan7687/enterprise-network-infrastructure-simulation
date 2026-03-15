# Network Topology Design

## Overview

The enterprise network is designed using a hierarchical three-layer model providing scalability, redundancy, and security. The topology supports multiple departments with distinct security requirements while maintaining efficient communication paths.

## Network Architecture

### Three-Layer Hierarchical Model

```
                    Internet
                        |
                    [Edge Router]
                        |
                    [Core Switch]
                        |
        +---------------+---------------+---------------+
        |               |               |               |
[Access Switch] [Access Switch] [Access Switch] [Access Switch]
   Admin          Engineering         HR            Guest
```

### Physical Topology

#### Core Layer
- **Device**: Cisco 3650 Layer 3 Switch
- **Purpose**: Inter-VLAN routing, network backbone
- **Connections**: 
  - Uplink to Edge Router (GigabitEthernet 0/1)
  - Downlinks to Access Switches (GigabitEthernet 0/2-0/5)

#### Distribution/Access Layer
- **Device**: 4x Cisco 2960 Layer 2 Switches
- **Purpose**: Departmental connectivity, access control
- **Port Configuration**: 24 access ports per switch

#### Edge Layer
- **Device**: Cisco 4321 Router
- **Purpose**: Internet connectivity, NAT, external routing
- **Connection**: GigabitEthernet 0/0 to Core Switch

## VLAN Design

### VLAN Allocation Strategy

| VLAN ID | Department | Purpose | Security Level | IP Subnet |
|---------|------------|---------|----------------|-----------|
| 10 | Administration | Management staff | High | 192.168.10.0/24 |
| 20 | Engineering | Development teams | Medium | 192.168.20.0/24 |
| 30 | Human Resources | HR personnel | Very High | 192.168.30.0/24 |
| 99 | Guest | Visitor access | Low | 192.168.99.0/24 |
| 100 | Management | Network infrastructure | Critical | 192.168.100.0/24 |

### VLAN Segmentation Rationale

1. **Administration VLAN 10**: 
   - Contains management servers and admin workstations
   - Requires access to all other departments for administration
   - DHCP and DNS servers located here

2. **Engineering VLAN 20**:
   - Development workstations and test servers
   - Requires access to shared resources but restricted from HR
   - Higher bandwidth allocation

3. **Human Resources VLAN 30**:
   - HR workstations and confidential employee data
   - Most restrictive access policies
   - Only accessible from Administration VLAN

4. **Guest Network VLAN 99**:
   - Temporary visitor access
   - Internet-only access, no internal network access
   - Isolated from corporate resources

5. **Management VLAN 100**:
   - Network device management interfaces
   - SNMP, syslog, and monitoring systems
   - Accessible only from Administration VLAN

## IP Addressing Scheme

### Subnet Design Principles

1. **Hierarchical Addressing**: Logical grouping by department
2. **Scalability**: 254 hosts per subnet for growth
3. **Security**: Clear separation between departments
4. **Efficiency**: Minimal routing table entries

### Detailed IP Allocation

#### Administration Network (192.168.10.0/24)
```
Network: 192.168.10.0
Gateway: 192.168.10.1 (Core Switch SVI)
DHCP Server: 192.168.10.10
DNS Server: 192.168.10.20
DHCP Range: 192.168.10.100 - 192.168.10.200
Static IPs: 192.168.10.1 - 192.168.10.50
```

#### Engineering Network (192.168.20.0/24)
```
Network: 192.168.20.0
Gateway: 192.168.20.1 (Core Switch SVI)
DHCP Range: 192.168.20.100 - 192.168.20.200
Static IPs: 192.168.20.1 - 192.168.20.50
Test Servers: 192.168.20.10 - 192.168.20.20
```

#### Human Resources Network (192.168.30.0/24)
```
Network: 192.168.30.0
Gateway: 192.168.30.1 (Core Switch SVI)
DHCP Range: 192.168.30.100 - 192.168.30.200
Static IPs: 192.168.30.1 - 192.168.30.50
HR Database: 192.168.30.10
```

#### Guest Network (192.168.99.0/24)
```
Network: 192.168.99.0
Gateway: 192.168.99.1 (Core Switch SVI)
DHCP Range: 192.168.99.100 - 192.168.99.200
Lease Time: 2 hours (short lease for guests)
```

#### Management Network (192.168.100.0/24)
```
Network: 192.168.100.0
Gateway: 192.168.100.1 (Core Switch SVI)
Core Switch Mgmt: 192.168.100.10
Access Switches: 192.168.100.11-192.168.100.14
Edge Router: 192.168.100.2
```

## Physical Connectivity

### Cable Specifications

- **Uplinks**: Fiber Optic (10 Gbps) between Core and Access switches
- **Access Connections**: Category 6 Ethernet (1 Gbps) to end devices
- **Router Connection**: Fiber Optic (10 Gbps) to Internet

### Port Mapping

#### Core Switch Port Assignment
```
Gig0/1: Edge Router Uplink
Gig0/2: Administration Access Switch
Gig0/3: Engineering Access Switch
Gig0/4: HR Access Switch
Gig0/5: Guest Access Switch
Gig0/6-10: Server Farm (DHCP/DNS)
Gig0/11-24: Redundancy and Future Expansion
```

#### Access Switch Port Assignment
```
Fa0/1-22: End User Devices
Fa0/23: Uplink to Core Switch
Fa0/24: Redundant Link (Future STP)
```

## Redundancy and High Availability

### Spanning Tree Protocol (STP)
- **Protocol**: Rapid PVST+
- **Root Bridge**: Core Switch (Priority 4096)
- **Backup Root**: Edge Router (Priority 8192)

### Link Redundancy
- **Primary Links**: Active connections as shown in topology
- **Backup Links**: Redundant fiber connections for critical paths
- **Failover Time**: Sub-second convergence with RSTP

## Security Design

### Network Segmentation
- **VLAN Isolation**: Each department in separate broadcast domain
- **Inter-VLAN Control**: ACLs on Core Switch SVIs
- **Guest Isolation**: Complete separation from corporate network

### Access Control Strategy
1. **Permit Required Traffic**: Only allow necessary communications
2. **Deny by Default**: Block all unspecified traffic
3. **Logging**: Log all denied traffic for security monitoring
4. **Regular Auditing**: Review ACL effectiveness quarterly

## Traffic Flow Analysis

### Normal Business Operations
```
Admin ↔ Engineering: Allowed (file sharing, email)
Admin ↔ HR: Allowed (HR system access)
Engineering ↔ HR: Blocked (security policy)
Guest ↔ Internal: Blocked (internet only)
All VLANs ↔ Internet: Allowed (via NAT)
```

### Management Traffic
```
Admin ↔ Network Devices: Allowed (SSH, HTTPS)
Network Devices ↔ Syslog Server: Allowed
All other management access: Blocked
```

## Scalability Considerations

### Growth Planning
- **IP Address Space**: /24 subnets provide 254 hosts each
- **VLAN Expansion**: Additional VLANs available (40-98, 101-999)
- **Port Capacity**: Access switches support 24 devices each
- **Bandwidth**: 10 Gbps backbone for future growth

### Future Enhancements
- **Wireless Integration**: Add WLAN controller
- **Remote Access**: VPN concentrator integration
- **Data Center**: Additional server VLANs
- **Branch Connectivity**: WAN router deployment

This topology design provides a solid foundation for enterprise networking while demonstrating advanced concepts in network architecture, security, and scalability.
