# Implementation Guide - Enterprise Network Project

## How to Run This Project

This enterprise network project is designed to be implemented in **Cisco Packet Tracer**. Since this is a network simulation project, you'll need to build the topology in Packet Tracer and apply the configurations provided.

## Prerequisites

1. **Cisco Packet Tracer 8.0+** installed on your computer
2. Basic understanding of Cisco IOS commands
3. Understanding of networking concepts (VLANs, routing, etc.)

## Step-by-Step Implementation

### 1. Create the Network Topology

#### Devices Required:
- **1x Cisco 3650 Layer 3 Switch** (Core Switch)
- **4x Cisco 2960 Layer 2 Switches** (Access Switches)
- **1x Cisco 4321 Router** (Edge Router)
- **2x Servers** (DHCP/DNS)
- **8x PCs** (2 per department for testing)

#### Physical Connections:
```
Core Switch (Gig0/1) ←→ Edge Router (Gig0/0)
Core Switch (Gig0/2) ←→ Admin Switch (Gig0/1)
Core Switch (Gig0/3) ←→ Engineering Switch (Gig0/1)
Core Switch (Gig0/4) ←→ HR Switch (Gig0/1)
Core Switch (Gig0/5) ←→ Guest Switch (Gig0/1)

Servers → Admin Switch (Fa0/1, Fa0/2)
Admin PCs → Admin Switch (Fa0/3, Fa0/4)
Engineering PCs → Engineering Switch (Fa0/1, Fa0/2)
HR PCs → HR Switch (Fa0/1, Fa0/2)
Guest PCs → Guest Switch (Fa0/1, Fa0/2)
```

### 2. Apply Device Configurations

#### Core Switch Configuration:
1. Open the Core Switch CLI
2. Copy and paste the configuration from `configuration/core-switch-config.txt`
3. Save the configuration: `write memory`

#### Access Switches Configuration:
1. For each access switch, open CLI
2. Copy relevant sections from `configuration/access-switch-config.txt`
3. Save the configuration: `write memory`

#### Router Configuration:
1. Open the Edge Router CLI
2. Copy configuration from `configuration/router-config.txt`
3. Save the configuration: `write memory`

### 3. Configure Servers

#### DHCP Server Setup:
1. Select the DHCP server in Packet Tracer
2. Go to Desktop → IP Configuration → DHCP
3. Configure pools for each VLAN:
   - 192.168.10.0/24 (Admin)
   - 192.168.20.0/24 (Engineering)
   - 192.168.30.0/24 (HR)
   - 192.168.99.0/24 (Guest)

#### DNS Server Setup:
1. Select the DNS server in Packet Tracer
2. Go to Desktop → IP Configuration → DNS
3. Add resource records for internal services
4. Configure forwarders for external resolution

### 4. Configure PCs

#### Set PCs to DHCP:
1. For each PC, go to Desktop → IP Configuration
2. Select DHCP
3. Verify IP assignment from correct subnet

#### Manual IP Configuration (if needed):
- **Admin PCs**: 192.168.10.x/24, Gateway: 192.168.10.1
- **Engineering PCs**: 192.168.20.x/24, Gateway: 192.168.20.1
- **HR PCs**: 192.168.30.x/24, Gateway: 192.168.30.1
- **Guest PCs**: 192.168.99.x/24, Gateway: 192.168.99.1

## Testing the Network

### Basic Connectivity Tests

#### 1. Test Gateway Connectivity:
```bash
# From Admin PC
ping 192.168.10.1

# From Engineering PC
ping 192.168.20.1

# From HR PC
ping 192.168.30.1

# From Guest PC
ping 192.168.99.1
```

#### 2. Test Inter-VLAN Routing:
```bash
# From Admin PC to Engineering
ping 192.168.20.100

# From Admin PC to HR
ping 192.168.30.100

# From Engineering PC to Admin
ping 192.168.10.100

# From Guest PC to Admin (should fail)
ping 192.168.10.100
```

#### 3. Test Internet Connectivity:
```bash
# From any internal PC
ping 8.8.8.8
```

### Service Testing

#### DHCP Testing:
1. Set a PC to DHCP mode
2. Verify it gets an IP from the correct pool
3. Check gateway and DNS settings

#### DNS Testing:
1. From any PC, try to resolve internal names:
   ```
   nslookup dc01.enterprise.local
   nslookup fileserver.enterprise.local
   ```

2. Test external name resolution:
   ```
   nslookup google.com
   ```

### Security Testing

#### ACL Testing:
1. **From Guest PC**: Try to access internal networks (should be blocked)
2. **From Engineering PC**: Try to access HR network (should be blocked)
3. **From Admin PC**: Access all departments (should work)

#### Port Security Testing:
1. Connect an unauthorized device to an access port
2. Verify the port shuts down due to security violation

## Verification Commands

### On Core Switch:
```bash
show ip interface brief
show vlan brief
show ip route
show access-lists
show ip ospf neighbor
```

### On Access Switches:
```bash
show vlan brief
show interfaces status
show port-security
show mac address-table
```

### On Router:
```bash
show ip interface brief
show ip route
show ip ospf neighbor
show ip nat translations
```

## Troubleshooting Common Issues

### VLAN Issues:
- Verify VLAN creation: `show vlan brief`
- Check trunk configuration: `show interfaces trunk`
- Verify access port assignment: `show interfaces switchport`

### Routing Issues:
- Check OSPF neighbors: `show ip ospf neighbor`
- Verify routing table: `show ip route`
- Test connectivity: `ping <gateway_ip>`

### DHCP Issues:
- Check DHCP bindings: `show ip dhcp binding`
- Verify IP helper addresses: `show running-config | include helper`
- Test DHCP from client: `ipconfig /renew` (Windows)

### Security Issues:
- Check ACL hit counts: `show access-lists`
- Verify port security: `show port-security`
- Check blocked traffic: `show logging`

## Project Demonstration Checklist

### For Portfolio/Interview Presentation:

1. **Network Design** (15 minutes)
   - Explain topology and design decisions
   - Show IP addressing scheme
   - Discuss VLAN segmentation strategy

2. **Configuration Demonstration** (20 minutes)
   - Show core switch configuration
   - Demonstrate VLAN setup
   - Explain routing protocol configuration
   - Show security implementation

3. **Testing and Validation** (15 minutes)
   - Demonstrate inter-VLAN routing
   - Show security policy enforcement
   - Test DHCP/DNS services
   - Verify internet connectivity

4. **Troubleshooting Scenario** (10 minutes)
   - Create a network issue
   - Demonstrate systematic troubleshooting
   - Show resolution process

## Advanced Features to Add

Once comfortable with the basic implementation, consider adding:

1. **High Availability**: HSRP/VRRP for gateway redundancy
2. **Wireless Integration**: Add WLAN controller and access points
3. **VPN Configuration**: Site-to-site and remote access VPNs
4. **QoS Implementation**: Traffic prioritization
5. **Network Monitoring**: SNMP and syslog configuration

## Tips for Success

1. **Start Simple**: Build the network incrementally
2. **Test Each Step**: Verify connectivity before proceeding
3. **Document Changes**: Keep track of modifications
4. **Practice Troubleshooting**: Develop systematic approach
5. **Understand the 'Why'**: Know why each configuration exists

This implementation provides a complete, production-ready enterprise network that demonstrates advanced networking skills suitable for System Engineer positions.
