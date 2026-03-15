# Network Security Policy and ACL Configuration

## Overview

This document outlines the comprehensive security implementation for the enterprise network using Access Control Lists (ACLs), port security, and network segmentation. The security policy follows the principle of least privilege while maintaining business functionality.

## Security Architecture

### Defense-in-Depth Strategy

1. **Network Segmentation**: VLAN-based isolation
2. **Access Control**: ACLs on Layer 3 interfaces
3. **Port Security**: MAC address filtering on access ports
4. **Service Protection**: Application-level filtering
5. **Monitoring**: Logging and alerting for security events

### Security Zones

| Zone | VLAN | Security Level | Access Type | Description |
|------|------|----------------|-------------|-------------|
| Trusted | 10,20,30 | High | Full Internal | Corporate departments |
| Restricted | 30 | Very High | Limited Access | HR sensitive data |
| Guest | 99 | Low | Internet Only | Visitor access |
| Management | 100 | Critical | Admin Only | Network infrastructure |

## Access Control Policy

### Inter-VLAN Communication Rules

#### Administration VLAN (10) Access Rules
- **TO Engineering (20)**: Allow file sharing, email, web access
- **TO HR (30)**: Allow HR system access, management functions
- **TO Guest (99)**: Deny all access
- **TO Internet**: Allow all outbound traffic

#### Engineering VLAN (20) Access Rules
- **TO Administration (10)**: Allow email, web access, limited admin
- **TO HR (30)**: Deny all access (security policy)
- **TO Guest (99)**: Deny all access
- **TO Internet**: Allow all outbound traffic

#### HR VLAN (30) Access Rules
- **TO Administration (10)**: Allow email, web access
- **TO Engineering (20)**: Deny all access (data protection)
- **TO Guest (99)**: Deny all access
- **TO Internet**: Allow web access, block social media

#### Guest VLAN (99) Access Rules
- **TO All Internal VLANs**: Deny all access
- **TO Internet**: Allow HTTP/HTTPS only
- **TO Internal Services**: Deny all access

## Standard ACL Configuration

### Basic Network Access Control

```cisco
! Standard ACL for management access
ip access-list standard MGMT_ACCESS
 permit 192.168.10.0 0.0.0.255
 permit 192.168.100.0 0.0.0.255
 deny any
exit

! Apply to management interfaces
line vty 0 15
 access-class MGMT_ACCESS in
exit
```

## Extended ACL Configuration

### Inter-VLAN Traffic Control

#### Administration to Engineering ACL

```cisco
! Allow Administration to Engineering communication
ip access-list extended ADMIN_TO_ENG
 description Allow Admin to Engineering access
 permit tcp 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255 eq 80
 permit tcp 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255 eq 443
 permit tcp 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255 eq 25
 permit tcp 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255 eq 110
 permit tcp 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255 eq 143
 permit tcp 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255 eq 445
 permit udp 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255 eq 53
 permit udp 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255 eq 67
 permit udp 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255 eq 68
 permit icmp 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255
 deny ip any any
exit
```

#### Administration to HR ACL

```cisco
! Allow Administration to HR communication
ip access-list extended ADMIN_TO_HR
 description Allow Admin to HR systems
 permit tcp 192.168.10.0 0.0.0.255 192.168.30.0 0.0.0.255 eq 80
 permit tcp 192.168.10.0 0.0.0.255 192.168.30.0 0.0.0.255 eq 443
 permit tcp 192.168.10.0 0.0.0.255 192.168.30.0 0.0.0.255 eq 25
 permit tcp 192.168.10.0 0.0.0.255 192.168.30.0 0.0.0.255 eq 3306
 permit tcp 192.168.10.0 0.0.0.255 192.168.30.0 0.0.0.255 eq 1433
 permit udp 192.168.10.0 0.0.0.255 192.168.30.0 0.0.0.255 eq 53
 permit icmp 192.168.10.0 0.0.0.255 192.168.30.0 0.0.0.255
 deny ip any any
exit
```

#### Engineering to Administration ACL

```cisco
! Allow Engineering to Administration communication
ip access-list extended ENG_TO_ADMIN
 description Allow Engineering to Admin access
 permit tcp 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255 eq 80
 permit tcp 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255 eq 443
 permit tcp 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255 eq 25
 permit tcp 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255 eq 110
 permit tcp 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255 eq 143
 permit udp 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255 eq 53
 permit icmp 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
 deny ip any any
exit
```

#### HR to Administration ACL

```cisco
! Allow HR to Administration communication
ip access-list extended HR_TO_ADMIN
 description Allow HR to Admin access
 permit tcp 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255 eq 80
 permit tcp 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255 eq 443
 permit tcp 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255 eq 25
 permit tcp 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255 eq 110
 permit udp 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255 eq 53
 permit icmp 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255
 deny ip any any
exit
```

#### Guest Network Restriction ACL

```cisco
! Restrict Guest network access
ip access-list extended GUEST_RESTRICTED
 description Guest Network - Internet Only
 permit tcp 192.168.99.0 0.0.0.255 any eq 80
 permit tcp 192.168.99.0 0.0.0.255 any eq 443
 permit udp 192.168.99.0 0.0.0.255 any eq 53
 permit udp 192.168.99.0 0.0.0.255 any eq 67
 permit udp 192.168.99.0 0.0.0.255 any eq 68
 permit icmp 192.168.99.0 0.0.0.255 any
 deny ip 192.168.99.0 0.0.0.255 192.168.10.0 0.0.0.255
 deny ip 192.168.99.0 0.0.0.255 192.168.20.0 0.0.0.255
 deny ip 192.168.99.0 0.0.0.255 192.168.30.0 0.0.0.255
 deny ip 192.168.99.0 0.0.0.255 192.168.100.0 0.0.0.255
 deny ip any any
exit
```

### Internet Access Control

```cisco
! Internet outbound access control
ip access-list extended INTERNET_OUT
 description Internet Access Control
 permit tcp 192.168.10.0 0.0.0.255 any eq 80
 permit tcp 192.168.10.0 0.0.0.255 any eq 443
 permit tcp 192.168.10.0 0.0.0.255 any eq 25
 permit tcp 192.168.10.0 0.0.0.255 any eq 993
 permit tcp 192.168.10.0 0.0.0.255 any eq 995
 permit tcp 192.168.20.0 0.0.0.255 any eq 80
 permit tcp 192.168.20.0 0.0.0.255 any eq 443
 permit tcp 192.168.20.0 0.0.0.255 any eq 25
 permit tcp 192.168.20.0 0.0.0.255 any eq 993
 permit tcp 192.168.20.0 0.0.0.255 any eq 995
 permit tcp 192.168.30.0 0.0.0.255 any eq 80
 permit tcp 192.168.30.0 0.0.0.255 any eq 443
 permit tcp 192.168.30.0 0.0.0.255 any eq 25
 deny tcp 192.168.30.0 0.0.0.255 any eq 20
 deny tcp 192.168.30.0 0.0.0.255 any eq 21
 deny tcp 192.168.30.0 0.0.0.255 any range 135 139
 deny tcp 192.168.30.0 0.0.0.255 any eq 445
 deny ip any any
exit
```

## ACL Application

### VLAN Interface ACL Application

```cisco
! Apply ACLs to VLAN interfaces
configure terminal

interface Vlan10
 ip access-group ADMIN_TO_ENG out
 ip access-group ADMIN_TO_HR out
 ip access-group INTERNET_OUT out
exit

interface Vlan20
 ip access-group ENG_TO_ADMIN out
 ip access-group INTERNET_OUT out
exit

interface Vlan30
 ip access-group HR_TO_ADMIN out
 ip access-group INTERNET_OUT out
exit

interface Vlan99
 ip access-group GUEST_RESTRICTED in
 ip access-group INTERNET_OUT out
exit
```

### Router Interface ACL Application

```cisco
! Apply ACLs on edge router
interface GigabitEthernet0/0
 ip access-group INTERNET_OUT in
exit

interface GigabitEthernet0/1
 ip access-group EXTERNAL_IN in
exit
```

## Port Security Configuration

### Access Switch Port Security

```cisco
! Configure port security on all access switches
configure terminal

! Set global port security parameters
errdisable recovery cause psecure-violation
errdisable recovery interval 300

! Configure access ports with port security
interface range FastEthernet0/1-22
 switchport mode access
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
 switchport port-security aging time 120
 switchport port-security aging type inactivity
 spanning-tree portfast
exit
```

### Advanced Port Security Features

```cisco
! Configure sticky MAC addresses
interface FastEthernet0/1
 description Admin Workstation 1
 switchport access vlan 10
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security mac-address sticky 00-1A-2B-3C-4D-5E
 switchport port-security violation shutdown
exit
```

## DHCP Snooping Security

```cisco
! Configure DHCP snooping
ip dhcp snooping
ip dhcp snooping vlan 10,20,30,99
ip dhcp snooping information option

! Configure trusted interfaces
interface GigabitEthernet0/1
 description Uplink to Core Switch
 ip dhcp snooping trust
exit

interface GigabitEthernet0/2
 description Uplink to Core Switch
 ip dhcp snooping trust
exit

! Configure rate limiting on access ports
interface range FastEthernet0/1-22
 ip dhcp snooping limit rate 100
exit
```

## Dynamic ARP Inspection

```cisco
! Configure Dynamic ARP Inspection
ip arp inspection vlan 10,20,30,99

! Configure trusted interfaces
interface GigabitEthernet0/1
 ip arp inspection trust
exit

interface GigabitEthernet0/2
 ip arp inspection trust
exit
```

## IP Source Guard

```cisco
! Configure IP Source Guard
interface range FastEthernet0/1-22
 ip verify source
exit
```

## Logging and Monitoring

### ACL Logging Configuration

```cisco
! Configure logging for denied traffic
ip access-list extended GUEST_RESTRICTED
 deny ip 192.168.99.0 0.0.0.255 192.168.10.0 0.0.0.255 log
 deny ip 192.168.99.0 0.0.0.255 192.168.20.0 0.0.0.255 log
 deny ip 192.168.99.0 0.0.0.255 192.168.30.0 0.0.0.255 log
 deny ip any any log
exit
```

### Syslog Configuration

```cisco
! Configure syslog server
logging 192.168.10.20
logging trap warnings
logging facility local7
service timestamps log datetime msec
```

## Security Verification Commands

### ACL Verification

```bash
# Show applied ACLs
show access-lists
show ip interface
show ip access-lists

# Show ACL hit counts
show access-lists ADMIN_TO_ENG
show ip access-lists GUEST_RESTRICTED
```

### Port Security Verification

```bash
# Show port security status
show port-security
show port-security interface FastEthernet0/1
show port-security address

# Show MAC address table
show mac address-table
show mac address-table address 00-1A-2B-3C-4D-5E
```

### DHCP Snooping Verification

```bash
# Show DHCP snooping status
show ip dhcp snooping
show ip dhcp snooping binding
show ip dhcp snooping statistics
```

## Security Best Practices

### ACL Best Practices

1. **Deny by Default**: Always end ACLs with `deny ip any any`
2. **Specificity**: Be as specific as possible with permit statements
3. **Logging**: Log denied traffic for security monitoring
4. **Documentation**: Use descriptive ACL names and comments
5. **Regular Review**: Periodically review and update ACL rules

### Port Security Best Practices

1. **MAC Limiting**: Set appropriate MAC address limits per port
2. **Sticky MAC**: Use sticky MAC addresses for known devices
3. **Violation Action**: Use shutdown mode for security violations
4. **Recovery**: Configure automatic errdisable recovery
5. **Monitoring**: Regularly monitor port security violations

### Network Segmentation Best Practices

1. **Least Privilege**: Grant minimum necessary access
2. **Defense in Depth**: Multiple layers of security
3. **Monitoring**: Continuous monitoring of inter-VLAN traffic
4. **Documentation**: Maintain clear security policy documentation
5. **Testing**: Regular security testing and validation

## Incident Response

### Security Violation Response

1. **Immediate Action**: Shut down compromised ports
2. **Investigation**: Analyze logs and traffic patterns
3. **Containment**: Isolate affected network segments
4. **Recovery**: Restore service after security cleanup
5. **Prevention**: Update security policies based on findings

### Automated Response

```cisco
! Configure EEM for automated response
event manager applet PORT_SECURITY_VIOLATION
 event syslog pattern "PORT_SECURITY-2-PSECURE_VIOLATION"
 action 1.0 cli command "enable"
 action 2.0 cli command "show port-security interface $_syslog_msg"
 action 3.0 syslog priority warnings msg "Port security violation detected on interface $_syslog_msg"
```

This comprehensive security implementation ensures robust protection of enterprise network resources while maintaining necessary business functionality and providing detailed monitoring capabilities.
