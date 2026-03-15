# Network Testing and Verification Procedures

## Overview

This document provides comprehensive testing procedures to verify the correct implementation of all network components and security policies. Systematic testing ensures network reliability, security compliance, and proper functionality of all configured services.

## Testing Methodology

### Testing Phases

1. **Basic Connectivity Testing**: Layer 2 and Layer 3 connectivity verification
2. **VLAN Testing**: VLAN isolation and inter-VLAN routing verification
3. **Service Testing**: DHCP, DNS, and application services testing
4. **Security Testing**: ACL and security policy validation
5. **Performance Testing**: Network performance and convergence testing
6. **Failover Testing**: Redundancy and high availability validation

### Test Environment Setup

- **Test Devices**: At least one PC per VLAN for comprehensive testing
- **Test Accounts**: Appropriate user accounts for service testing
- **Test Tools**: Ping, traceroute, nslookup, telnet, web browsers
- **Documentation**: Test result templates for consistent reporting

## Basic Connectivity Testing

### Physical Layer Testing

#### Interface Status Verification

```bash
# Check interface status on all devices
show ip interface brief
show interfaces status
show interfaces GigabitEthernet0/1
show interfaces FastEthernet0/1
```

#### Expected Results

| Device | Interface | Status | Protocol | Description |
|--------|-----------|--------|----------|-------------|
| Core Switch | Gig0/1 | up | up | Connection to Router |
| Core Switch | Gig0/2-5 | up | up | Connections to Access Switches |
| Access Switches | Gig0/1 | up | up | Uplink to Core |
| Access Switches | Fa0/1-22 | up | up | End device connections |

### Layer 2 Connectivity Testing

#### VLAN Verification

```bash
# Verify VLAN configuration on core switch
show vlan brief
show vlan id 10
show vlan id 20
show vlan id 30
show vlan id 99

# Verify VLAN configuration on access switches
show vlan brief
show interfaces switchport
show interfaces trunk
```

#### Expected VLAN Results

- All VLANs should be created and active
- Trunk ports should carry correct VLANs
- Access ports should be assigned to correct VLANs
- Native VLAN should be 999 on all trunk links

#### MAC Address Table Testing

```bash
# Verify MAC address learning
show mac address-table
show mac address-table address <PC_MAC>
show mac address-table dynamic
```

### Layer 3 Connectivity Testing

#### IP Configuration Verification

```bash
# Verify SVI configuration
show ip interface brief | include Vlan
show ip interface Vlan10
show ip interface Vlan20
show ip interface Vlan30
show ip interface Vlan99

# Verify routing table
show ip route
show ip route connected
show ip route static
```

#### Ping Testing

```bash
# Test gateway connectivity
ping 192.168.10.1          # Admin gateway
ping 192.168.20.1          # Engineering gateway
ping 192.168.30.1          # HR gateway
ping 192.168.99.1          # Guest gateway

# Test inter-VLAN connectivity
ping 192.168.10.1          # From Engineering to Admin
ping 192.168.20.1          # From Admin to Engineering
ping 192.168.30.1          # From Admin to HR

# Test internet connectivity
ping 8.8.8.8               # Google DNS
ping 1.1.1.1               # Cloudflare DNS
```

## VLAN and Inter-VLAN Routing Testing

### VLAN Isolation Testing

#### Test Matrix

| Source VLAN | Target VLAN | Expected Result | Test Command |
|-------------|-------------|-----------------|--------------|
| 10 (Admin) | 20 (Eng) | Allow (specific ports) | ping 192.168.20.100 |
| 10 (Admin) | 30 (HR) | Allow (specific ports) | ping 192.168.30.100 |
| 20 (Eng) | 30 (HR) | Deny | ping 192.168.30.100 |
| 99 (Guest) | 10 (Admin) | Deny | ping 192.168.10.100 |
| 99 (Guest) | 20 (Eng) | Deny | ping 192.168.20.100 |
| 99 (Guest) | 30 (HR) | Deny | ping 192.168.30.100 |

#### VLAN Testing Commands

```bash
# From Admin PC (192.168.10.100)
ping 192.168.20.100        # Should succeed
ping 192.168.30.100        # Should succeed
ping 192.168.99.100        # Should fail

# From Engineering PC (192.168.20.100)
ping 192.168.10.100        # Should succeed
ping 192.168.30.100        # Should fail
ping 192.168.99.100        # Should fail

# From HR PC (192.168.30.100)
ping 192.168.10.100        # Should succeed
ping 192.168.20.100        # Should fail
ping 192.168.99.100        # Should fail

# From Guest PC (192.168.99.100)
ping 192.168.10.100        # Should fail
ping 192.168.20.100        # Should fail
ping 192.168.30.100        # Should fail
ping 8.8.8.8               # Should succeed
```

### Traceroute Testing

```bash
# Test routing paths
traceroute 192.168.20.100  # From Admin to Engineering
traceroute 192.168.30.100  # From Admin to HR
traceroute 8.8.8.8          # From any VLAN to internet
```

## Service Testing

### DHCP Service Testing

#### DHCP Client Testing

```bash
# Windows DHCP testing
ipconfig /release
ipconfig /renew
ipconfig /all

# Linux DHCP testing
dhclient -r eth0
dhclient eth0
ip addr show
```

#### Expected DHCP Results

| VLAN | Expected IP Range | Expected Gateway | Expected DNS |
|------|-------------------|------------------|--------------|
| 10 | 192.168.10.100-200 | 192.168.10.1 | 192.168.10.20 |
| 20 | 192.168.20.100-200 | 192.168.20.1 | 192.168.10.20 |
| 30 | 192.168.30.100-200 | 192.168.30.1 | 192.168.10.20 |
| 99 | 192.168.99.100-200 | 192.168.99.1 | 8.8.8.8 |

#### DHCP Server Verification

```bash
# Windows DHCP server commands
Get-DhcpServerv4Scope
Get-DhcpServerv4Lease -ScopeId 192.168.10.0
Get-DhcpServerv4Statistics

# Cisco DHCP commands
show ip dhcp binding
show ip dhcp conflict
show ip dhcp server statistics
```

### DNS Service Testing

#### DNS Resolution Testing

```bash
# Test internal DNS resolution
nslookup dc01.enterprise.local
nslookup dns01.enterprise.local
nslookup fileserver.enterprise.local

# Test external DNS resolution
nslookup google.com
nslookup cisco.com

# Test reverse DNS lookup
nslookup 192.168.10.20
nslookup 8.8.8.8
```

#### Expected DNS Results

- Internal names should resolve to internal IP addresses
- External names should resolve via forwarders
- Reverse lookups should work for internal addresses

#### DNS Server Verification

```bash
# Windows DNS commands
Get-DnsServerZone
Get-DnsServerResourceRecord -ZoneName "enterprise.local"
Clear-DnsServerCache

# Linux BIND commands
named-checkzone enterprise.local /var/named/enterprise.local.zone
dig @192.168.10.20 enterprise.local
dig @192.168.10.20 google.com
```

## Security Testing

### ACL Testing

#### ACL Verification Commands

```bash
# Show applied ACLs
show access-lists
show ip access-lists
show ip interface

# Show ACL hit counts
show access-lists ADMIN_TO_ENG
show access-lists GUEST_RESTRICTED
```

#### ACL Functionality Testing

```bash
# Test allowed traffic (should succeed)
telnet 192.168.20.100 80      # Admin to Engineering HTTP
telnet 192.168.30.100 443     # Admin to HR HTTPS
ping 192.168.10.100           # Engineering to Admin

# Test denied traffic (should fail)
telnet 192.168.30.100 3306    # Engineering to HR MySQL
ping 192.168.10.100           # Guest to Admin
telnet 192.168.20.100 22      # Guest to Engineering SSH
```

### Port Security Testing

#### Port Security Verification

```bash
# Show port security status
show port-security
show port-security interface FastEthernet0/1
show port-security address

# Test port security violation
# Connect unauthorized device to access port
# Verify port shuts down
```

#### Expected Port Security Behavior

- Authorized devices should connect normally
- Unauthorized devices should trigger port shutdown
- Sticky MAC addresses should be learned and retained

### DHCP Snooping Testing

#### DHCP Snooping Verification

```bash
# Show DHCP snooping status
show ip dhcp snooping
show ip dhcp snooping binding
show ip dhcp snooping statistics
```

#### DHCP Snooping Testing

- Connect legitimate DHCP client → Should work normally
- Connect rogue DHCP server → Should be blocked
- Verify DHCP binding table entries

## Performance Testing

### Bandwidth Testing

#### Throughput Testing

```bash
# Use iperf for bandwidth testing
# On server: iperf -s
# On client: iperf -c <server_ip> -t 60

# Test inter-VLAN throughput
# Test internet throughput
```

### Latency Testing

#### Latency Measurement

```bash
# Continuous ping for latency measurement
ping -t 192.168.10.1          # Windows
ping 192.168.10.1             # Linux (use -c for count)

# Measure jitter and packet loss
mtr 192.168.20.1
```

### Convergence Testing

#### OSPF Convergence Testing

```bash
# Test OSPF convergence
# 1. Shutdown OSPF on one router
# 2. Measure convergence time
# 3. Verify backup routes are used

# Commands
debug ip ospf events
show ip ospf neighbor
show ip route
```

## Failover Testing

### Redundancy Testing

#### Link Failure Testing

```bash
# Test link redundancy
# 1. Shutdown primary uplink
interface GigabitEthernet0/2
shutdown

# 2. Verify traffic uses backup path
show spanning-tree
show ip route

# 3. Restore primary link
no shutdown
```

#### Device Failure Testing

```bash
# Test device redundancy
# 1. Power down access switch
# 2. Verify other switches continue functioning
# 3. Test failback when device restored
```

## Comprehensive Test Checklist

### Pre-Deployment Checklist

- [ ] All physical connections verified
- [ ] Interface status confirmed up/up
- [ ] VLAN configuration completed
- [ ] SVI interfaces configured and up
- [ ] Routing protocols configured and converged
- [ ] DHCP pools created and activated
- [ ] DNS zones configured and resolving
- [ ] ACLs created and applied
- [ ] Port security configured on access ports
- [ ] NAT configuration verified

### Functional Testing Checklist

- [ ] Intra-VLAN connectivity working
- [ ] Inter-VLAN routing functional
- [ ] DHCP clients obtaining addresses
- [ ] DNS resolution working internally
- [ ] DNS resolution working externally
- [ ] Internet access from all VLANs
- [ ] Guest network isolated from internal
- [ ] ACL policies enforced correctly
- [ ] Port security violations detected

### Security Testing Checklist

- [ ] Unauthorized inter-VLAN access blocked
- [ ] Guest network isolation verified
- [ ] Port security violations trigger shutdown
- [ ] DHCP snooping blocks rogue servers
- [ ] ACL logging captures denied traffic
- [ ] Management access restricted properly

## Test Documentation Template

### Test Results Summary

| Test Case | Expected Result | Actual Result | Status | Notes |
|-----------|----------------|---------------|--------|-------|
| Admin to Eng Ping | Success | Success | Pass | |
| Eng to HR Ping | Failure | Failure | Pass | |
| Guest to Admin Ping | Failure | Failure | Pass | |
| DHCP Client Lease | Success | Success | Pass | |
| Internal DNS | Success | Success | Pass | |
| External DNS | Success | Success | Pass | |

### Issue Tracking

| Issue ID | Description | Severity | Status | Resolution |
|----------|-------------|----------|--------|------------|
| NET-001 | ACL blocking legitimate traffic | High | Open | |
| NET-002 | DHCP lease time too short | Medium | Resolved | |

## Automated Testing Scripts

### PowerShell Test Script

```powershell
# Network connectivity test script
$testTargets = @{
    "Admin Gateway" = "192.168.10.1"
    "Engineering Gateway" = "192.168.20.1"
    "HR Gateway" = "192.168.30.1"
    "Guest Gateway" = "192.168.99.1"
    "Internet DNS" = "8.8.8.8"
}

foreach ($target in $testTargets.GetEnumerator()) {
    $result = Test-Connection -ComputerName $target.Value -Count 2 -Quiet
    Write-Host "$($target.Key): $result"
}
```

### Bash Test Script

```bash
#!/bin/bash
# Network connectivity test script

targets=(
    "192.168.10.1:Admin_Gateway"
    "192.168.20.1:Engineering_Gateway"
    "192.168.30.1:HR_Gateway"
    "192.168.99.1:Guest_Gateway"
    "8.8.8.8:Internet_DNS"
)

for target in "${targets[@]}"; do
    ip=$(echo $target | cut -d: -f1)
    name=$(echo $target | cut -d: -f2)
    
    if ping -c 2 $ip > /dev/null 2>&1; then
        echo "$name: PASS"
    else
        echo "$name: FAIL"
    fi
done
```

## Troubleshooting Guide

### Common Issues and Solutions

#### Connectivity Issues

1. **Problem**: Cannot ping gateway
   - **Solution**: Check VLAN membership, SVI status, IP configuration

2. **Problem**: Inter-VLAN routing not working
   - **Solution**: Verify IP routing enabled, ACLs not blocking, OSPF converged

3. **Problem**: Internet access not working
   - **Solution**: Check NAT configuration, default route, ISP connectivity

#### Service Issues

1. **Problem**: DHCP not assigning addresses
   - **Solution**: Check DHCP pool, IP helper, server status

2. **Problem**: DNS resolution failing
   - **Solution**: Check DNS server, forwarders, firewall rules

#### Security Issues

1. **Problem**: ACL blocking legitimate traffic
   - **Solution**: Review ACL rules, check hit counts, verify order

2. **Problem**: Port security shutting down ports
   - **Solution**: Check MAC address limits, sticky configuration

This comprehensive testing methodology ensures all network components function correctly and security policies are properly enforced before production deployment.
