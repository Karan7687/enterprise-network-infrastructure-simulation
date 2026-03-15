# DHCP and DNS Server Configuration

## Overview

This document provides comprehensive configuration guidelines for DHCP (Dynamic Host Configuration Protocol) and DNS (Domain Name System) services in the enterprise network. These services are essential for automatic IP address management and name resolution across all VLANs.

## Service Architecture

### Server Placement

- **DHCP Server**: Located in Administration VLAN (192.168.10.10)
- **DNS Server**: Located in Administration VLAN (192.168.10.20)
- **Redundancy**: Secondary servers can be deployed in Engineering VLAN
- **Access**: All VLANs access services via IP helper addresses

### Service Scope

| Service | Target VLANs | IP Address | Purpose |
|---------|---------------|------------|---------|
| DHCP | All VLANs (10,20,30,99) | 192.168.10.10 | Automatic IP assignment |
| DNS | All VLANs (10,20,30,99) | 192.168.10.20 | Name resolution |
| DHCP Relay | Core Switch SVIs | N/A | Forward DHCP broadcasts |

## DHCP Server Configuration

### Windows Server DHCP Configuration

#### DHCP Scope Creation

```powershell
# Create DHCP scope for Administration VLAN
Add-DhcpServerv4Scope -Name "Administration" -StartRange 192.168.10.100 -EndRange 192.168.10.200 -SubnetMask 255.255.255.0 -Description "Administration Department"

# Set scope options
Set-DhcpServerv4OptionValue -ScopeId 192.168.10.0 -DnsServer 192.168.10.20 -Router 192.168.10.1 -DomainName "enterprise.local"

# Create DHCP scope for Engineering VLAN
Add-DhcpServerv4Scope -Name "Engineering" -StartRange 192.168.20.100 -EndRange 192.168.20.200 -SubnetMask 255.255.255.0 -Description "Engineering Department"

# Set scope options
Set-DhcpServerv4OptionValue -ScopeId 192.168.20.0 -DnsServer 192.168.10.20 -Router 192.168.20.1 -DomainName "enterprise.local"

# Create DHCP scope for HR VLAN
Add-DhcpServerv4Scope -Name "Human Resources" -StartRange 192.168.30.100 -EndRange 192.168.30.200 -SubnetMask 255.255.255.0 -Description "HR Department"

# Set scope options
Set-DhcpServerv4OptionValue -ScopeId 192.168.30.0 -DnsServer 192.168.10.20 -Router 192.168.30.1 -DomainName "enterprise.local"

# Create DHCP scope for Guest VLAN
Add-DhcpServerv4Scope -Name "Guest Network" -StartRange 192.168.99.100 -EndRange 192.168.99.200 -SubnetMask 255.255.255.0 -Description "Guest Access"

# Set scope options with shorter lease time
Set-DhcpServerv4OptionValue -ScopeId 192.168.99.0 -DnsServer 8.8.8.8 -Router 192.168.99.1 -DomainName "guest.enterprise.local"
Set-DhcpServerv4Scope -ScopeId 192.168.99.0 -LeaseDuration 2:00:00
```

#### DHCP Reservations

```powershell
# Reserve IP for critical servers
Add-DhcpServerv4Reservation -ScopeId 192.168.10.0 -IPAddress 192.168.10.50 -ClientId 00-15-5D-01-23-45 -Description "File Server"
Add-DhcpServerv4Reservation -ScopeId 192.168.20.0 -IPAddress 192.168.20.50 -ClientId 00-15-5D-01-23-46 -Description "Build Server"
Add-DhcpServerv4Reservation -ScopeId 192.168.30.0 -IPAddress 192.168.30.50 -ClientId 00-15-5D-01-23-47 -Description "HR Database Server"
```

### Cisco IOS DHCP Server Configuration (Alternative)

```cisco
! Configure DHCP service on router
configure terminal
ip dhcp excluded-address 192.168.10.1 192.168.10.50
ip dhcp excluded-address 192.168.20.1 192.168.20.50
ip dhcp excluded-address 192.168.30.1 192.168.30.50
ip dhcp excluded-address 192.168.99.1 192.168.99.50

! Create DHCP pool for Administration
ip dhcp pool ADMIN_POOL
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 192.168.10.20
 domain-name enterprise.local
 lease 8

! Create DHCP pool for Engineering
ip dhcp pool ENGINEERING_POOL
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
 dns-server 192.168.10.20
 domain-name enterprise.local
 lease 8

! Create DHCP pool for HR
ip dhcp pool HR_POOL
 network 192.168.30.0 255.255.255.0
 default-router 192.168.30.1
 dns-server 192.168.10.20
 domain-name enterprise.local
 lease 8

! Create DHCP pool for Guest
ip dhcp pool GUEST_POOL
 network 192.168.99.0 255.255.255.0
 default-router 192.168.99.1
 dns-server 8.8.8.8
 domain-name guest.enterprise.local
 lease 0 2
```

## DHCP Relay Configuration

### Core Switch IP Helper Configuration

```cisco
! Configure IP helper addresses on VLAN interfaces
configure terminal

interface Vlan10
 ip helper-address 192.168.10.10
exit

interface Vlan20
 ip helper-address 192.168.10.10
exit

interface Vlan30
 ip helper-address 192.168.10.10
exit

interface Vlan99
 ip helper-address 192.168.10.10
exit
```

### DHCP Relay Security

```cisco
! Configure DHCP snooping for security
ip dhcp snooping
ip dhcp snooping vlan 10,20,30,99

! Configure trusted interfaces
interface GigabitEthernet0/1
 ip dhcp snooping trust
exit

interface GigabitEthernet0/2
 ip dhcp snooping trust
exit

interface GigabitEthernet0/3
 ip dhcp snooping trust
exit

interface GigabitEthernet0/4
 ip dhcp snooping trust
exit

interface GigabitEthernet0/5
 ip dhcp snooping trust
exit

! Configure rate limiting on access ports
interface range FastEthernet0/1-22
 ip dhcp snooping limit rate 100
exit
```

## DNS Server Configuration

### Windows Server DNS Configuration

#### Forward Lookup Zones

```powershell
# Create primary forward lookup zone
Add-DnsServerPrimaryZone -Name "enterprise.local" -ReplicationScope Forest -DynamicUpdate Secure

# Create A records for servers
Add-DnsServerResourceRecordA -Name "dc01" -ZoneName "enterprise.local" -IPv4Address 192.168.10.10
Add-DnsServerResourceRecordA -Name "dns01" -ZoneName "enterprise.local" -IPv4Address 192.168.10.20
Add-DnsServerResourceRecordA -Name "fileserver" -ZoneName "enterprise.local" -IPv4Address 192.168.10.50
Add-DnsServerResourceRecordA -Name "buildserver" -ZoneName "enterprise.local" -IPv4Address 192.168.20.50
Add-DnsServerResourceRecordA -Name "hrdb" -ZoneName "enterprise.local" -IPv4Address 192.168.30.50

# Create CNAME records
Add-DnsServerResourceRecordCName -Name "www" -ZoneName "enterprise.local" -HostNameAlias "fileserver.enterprise.local"
Add-DnsServerResourceRecordCName -Name "mail" -ZoneName "enterprise.local" -HostNameAlias "dc01.enterprise.local"

# Create MX record
Add-DnsServerResourceRecordMX -Name "@" -ZoneName "enterprise.local" -MailExchange "mail.enterprise.local" -Preference 10
```

#### Reverse Lookup Zones

```powershell
# Create reverse lookup zones
Add-DnsServerPrimaryZone -NetworkId "192.168.10.0/24" -ReplicationScope Forest -DynamicUpdate Secure
Add-DnsServerPrimaryZone -NetworkId "192.168.20.0/24" -ReplicationScope Forest -DynamicUpdate Secure
Add-DnsServerPrimaryZone -NetworkId "192.168.30.0/24" -ReplicationScope Forest -DynamicUpdate Secure
Add-DnsServerPrimaryZone -NetworkId "192.168.99.0/24" -ReplicationScope Forest -DynamicUpdate Secure

# Create PTR records
Add-DnsServerResourceRecordPtr -Name "10" -ZoneName "10.168.192.in-addr.arpa" -PtrDomainName "dc01.enterprise.local"
Add-DnsServerResourceRecordPtr -Name "20" -ZoneName "10.168.192.in-addr.arpa" -PtrDomainName "dns01.enterprise.local"
```

#### Forwarders Configuration

```powershell
# Configure DNS forwarders to internet DNS servers
Add-DnsServerForwarder -IPAddress 8.8.8.8,8.8.4.4 -PassThru
```

### BIND DNS Configuration (Linux Alternative)

#### named.conf Configuration

```bash
# /etc/named.conf
options {
    directory "/var/named";
    forwarders { 8.8.8.8; 8.8.4.4; };
    allow-query { any; };
    recursion yes;
};

zone "enterprise.local" IN {
    type master;
    file "enterprise.local.zone";
    allow-update { none; };
};

zone "10.168.192.in-addr.arpa" IN {
    type master;
    file "192.168.10.rev";
    allow-update { none; };
};

zone "20.168.192.in-addr.arpa" IN {
    type master;
    file "192.168.20.rev";
    allow-update { none; };
};

zone "30.168.192.in-addr.arpa" IN {
    type master;
    file "192.168.30.rev";
    allow-update { none; };
};
```

#### Zone File Configuration

```bash
# /var/named/enterprise.local.zone
$TTL 86400
@   IN  SOA ns1.enterprise.local. admin.enterprise.local. (
        2024031501  ; Serial
        3600        ; Refresh
        1800        ; Retry
        604800      ; Expire
        86400 )     ; Minimum TTL

; Name servers
@       IN  NS  ns1.enterprise.local.
ns1     IN  A   192.168.10.20

; A records
dc01    IN  A   192.168.10.10
dns01   IN  A   192.168.10.20
fileserver IN A 192.168.10.50
buildserver IN A 192.168.20.50
hrdb    IN  A   192.168.30.50

; CNAME records
www     IN  CNAME   fileserver.enterprise.local.
mail    IN  CNAME   dc01.enterprise.local.

; MX record
@       IN  MX  10  mail.enterprise.local.
```

## Service Integration

### DHCP-DNS Integration

#### Windows DHCP Dynamic DNS Updates

```powershell
# Configure DHCP to update DNS records
Set-DhcpServerv4OptionValue -ComputerName "dc01.enterprise.local" -DnsDynamicUpdate Always
Set-DhcpServerv4OptionValue -ComputerName "dc01.enterprise.local" -DnsUpdateProtection $false
```

#### Linux DHCP-DNS Integration

```bash
# /etc/dhcp/dhcpd.conf
ddns-update-style interim;
ddns-updates on;
ddns-domainname "enterprise.local";
ignore client-updates;

zone enterprise.local. {
    primary 192.168.10.20;
    key DHCP_UPDATER;
}

key DHCP_UPDATER {
    algorithm HMAC-MD5;
    secret "YourBase64EncodedSecretKey";
}
```

## High Availability Configuration

### DHCP Failover Setup

```powershell
# Configure DHCP failover relationship
Add-DhcpServerv4Failover -Name "Primary-Failover" -PartnerServer "dc02.enterprise.local" -SharedSecret "StrongPassword123" -MaxClientLeadTime 2:00:00 -AutoStateTransition $true -Force
```

### DNS Redundancy

```powershell
# Configure secondary DNS server
Add-DnsServerSecondaryZone -Name "enterprise.local" -MasterServers 192.168.10.20 -ReplicationScope Forest
```

## Monitoring and Troubleshooting

### DHCP Monitoring Commands

```bash
# Windows DHCP commands
Get-DhcpServerv4Scope
Get-DhcpServerv4Lease -ScopeId 192.168.10.0
Get-DhcpServerv4Statistics

# Cisco DHCP commands
show ip dhcp binding
show ip dhcp conflict
show ip dhcp server statistics
debug ip dhcp server packet
```

### DNS Monitoring Commands

```bash
# Windows DNS commands
Get-DnsServerZone
Get-DnsServerResourceRecord -ZoneName "enterprise.local"
Clear-DnsServerCache

# Linux BIND commands
named-checkzone enterprise.local /var/named/enterprise.local.zone
rndc status
rndc reload
dig @192.168.10.20 enterprise.local
nslookup dc01.enterprise.local 192.168.10.20
```

### Common Troubleshooting Scenarios

#### DHCP Issues

```bash
# Client not getting IP address
# 1. Check DHCP server status
# 2. Verify IP helper configuration
# 3. Check DHCP scope availability
# 4. Verify network connectivity

# Commands
show ip interface brief | include Vlan
show ip dhcp binding
ping 192.168.10.10
```

#### DNS Issues

```bash
# Name resolution failures
# 1. Check DNS server service status
# 2. Verify forward lookup zones
# 3. Check forwarder configuration
# 4. Test resolution

# Commands
nslookup dc01.enterprise.local
dig enterprise.local
telnet 192.168.10.20 53
```

## Security Considerations

### DHCP Security

```cisco
! DHCP snooping configuration
ip dhcp snooping
ip dhcp snooping vlan 10,20,30,99
ip dhcp snooping information option
ip dhcp snooping limit rate 100

! Option 82 configuration
ip dhcp snooping information option allow-untrusted
```

### DNS Security

```powershell
# Configure DNSSEC validation
Set-DnsServerSetting -ComputerName "dns01.enterprise.local" -EnableDnsSecValidation $true

# Configure DNS response rate limiting
Set-DnsServerSetting -ComputerName "dns01.enterprise.local" -ResponseRateLimitEnabled $true -ResponseRateLimitPerClient 5 -ResponseRateLimitWindow 5
```

## Performance Optimization

### DHCP Performance

```cisco
! Configure DHCP conflict detection
ip dhcp conflict logging
ip dhcp conflict detection time 2
```

### DNS Performance

```bash
# Configure BIND caching
options {
    max-cache-size 512m;
    max-cache-ttl 86400;
    max-ncache-ttl 3600;
};
```

This comprehensive DHCP and DNS configuration ensures reliable IP address management and name resolution services across the entire enterprise network with proper security, redundancy, and performance optimization.
