# Output Verification Guide - How to See Network Results

## Overview

This guide shows you exactly how to see and verify the output of your network implementation in Cisco Packet Tracer. You'll learn where to find logs, status information, and test results.

## 1. Real-Time Network Status

### Device Status LEDs

In Packet Tracer, look at the device LEDs:

- **Green**: Interface is up and working
- **Red**: Interface is down or error
- **Orange**: Interface is administratively down
- **Blinking Green**: Active data transmission

### Switch Status Indicators

```
Core Switch LEDs:
- Power: Green (device on)
- SYST: Blinking Green (system active)
- RPS: Off (redundant power not used)
- STAT: Solid Green (status mode)
- DUPLX: Green (full duplex)
- SPEED: Green (1000 Mbps)
- MODE: Green (switch mode)
```

## 2. Command Line Interface (CLI) Outputs

### Accessing CLI

1. **Click on any device** in Packet Tracer
2. **Click the "CLI" tab** (or press Ctrl+T)
3. **Enter privileged mode**: `enable`
4. **View configurations**: `show running-config`

### Essential Show Commands

#### Core Switch Verification:
```bash
# Enter privileged mode
enable

# Check all interfaces
show ip interface brief

# Check VLAN status
show vlan brief

# Check routing table
show ip route

# Check OSPF neighbors
show ip ospf neighbor

# Check ACL status
show access-lists

# Check MAC address table
show mac address-table

# Check spanning tree
show spanning-tree
```

#### Expected Output Examples:

**Interface Status Output:**
```
Interface              IP-Address      OK? Method Status                Protocol
Vlan10                 192.168.10.1    YES manual up                    up
Vlan20                 192.168.20.1    YES manual up                    up
Vlan30                 192.168.30.1    YES manual up                    up
Vlan99                 192.168.99.1    YES manual up                    up
Gig0/1                 192.168.100.1   YES manual up                    up
```

**VLAN Status Output:**
```
VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
10   ADMIN                            active    Fa0/1, Fa0/2, Fa0/3, Fa0/4
20   ENGINEERING                      active    Fa0/5, Fa0/6, Fa0/7, Fa0/8
30   HR                               active    Fa0/9, Fa0/10, Fa0/11, Fa0/12
99   GUEST                            active    Fa0/13, Fa0/14, Fa0/15, Fa0/16
```

## 3. PC/Desktop Output Verification

### Accessing PC Desktop

1. **Click on any PC** in Packet Tracer
2. **Click "Desktop" tab**
3. **Choose the application you want to test**

### IP Configuration Output

**Desktop → IP Configuration:**
```
IPv4 Address: 192.168.10.100
Subnet Mask: 255.255.255.0
Default Gateway: 192.168.10.1
DNS Server: 192.168.10.20
DHCP Server: 192.168.10.10
```

### Command Prompt Testing

**Desktop → Command Prompt:**

```bash
# Test gateway connectivity
C:\> ping 192.168.10.1

Pinging 192.168.10.1 with 32 bytes of data:
Reply from 192.168.10.1: bytes=32 time=1ms TTL=255
Reply from 192.168.10.1: bytes=32 time=1ms TTL=255
Reply from 192.168.10.1: bytes=32 time=1ms TTL=255
Reply from 192.168.10.1: bytes=32 time=1ms TTL=255

Ping statistics for 192.168.10.1:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```

```bash
# Test inter-VLAN routing
C:\> ping 192.168.20.100

Pinging 192.168.20.100 with 32 bytes of data:
Reply from 192.168.20.100: bytes=32 time=2ms TTL=254
Reply from 192.168.20.100: bytes=32 time=2ms TTL=254
Reply from 192.168.20.100: bytes=32 time=2ms TTL=254
Reply from 192.168.20.100: bytes=32 time=2ms TTL=254
```

```bash
# Test internet connectivity
C:\> ping 8.8.8.8

Pinging 8.8.8.8 with 32 bytes of data:
Reply from 8.8.8.8: bytes=32 time=15ms TTL=118
Reply from 8.8.8.8: bytes=32 time=16ms TTL=118
Reply from 8.8.8.8: bytes=32 time=15ms TTL=118
Reply from 8.8.8.8: bytes=32 time=16ms TTL=118
```

### Web Browser Testing

**Desktop → Web Browser:**

1. **Internal Web Server Test:**
   - URL: `http://fileserver.enterprise.local`
   - Expected: Should load internal web page

2. **External Web Test:**
   - URL: `http://google.com`
   - Expected: Should load Google homepage

## 4. DNS Resolution Output

### Using Command Prompt

```bash
# Test internal DNS resolution
C:\> nslookup dc01.enterprise.local
Server:  dns01.enterprise.local
Address: 192.168.10.20

Name:    dc01.enterprise.local
Address: 192.168.10.10

# Test external DNS resolution
C:\> nslookup google.com
Server:  dns01.enterprise.local
Address: 192.168.10.20

Non-authoritative answer:
Name:    google.com
Addresses: 142.250.191.14
          142.250.191.78
```

## 5. Simulation Mode Output

### Using Simulation Mode

1. **Click "Simulation" mode** (bottom right of Packet Tracer)
2. **Add a simple PDU** (click envelope icon, then source and destination)
3. **Click "Auto Capture"** to see packet flow
4. **Observe the packet path** through the network

### Expected Packet Flow

**Admin PC to Engineering PC:**
```
1. Admin PC (192.168.10.100) → Core Switch (VLAN10)
2. Core Switch performs routing lookup
3. Core Switch → Engineering Switch (VLAN20)
4. Engineering Switch → Engineering PC (192.168.20.100)
```

## 6. Server Output Verification

### DHCP Server Output

**DHCP Server → Services → DHCP:**

```
Pool: Administration
Default Gateway: 192.168.10.1
DNS Server: 192.168.10.20
Domain Name: enterprise.local
Lease Duration: 8 hours
Address Pool: 192.168.10.100 - 192.168.10.200

Active Leases:
192.168.10.100 - 00:50:56:C0:00:01 - Admin PC 1
192.168.10.101 - 00:50:56:C0:00:02 - Admin PC 2
```

### DNS Server Output

**DNS Server → Services → DNS:**

```
Resource Records:
dc01.enterprise.local    A    192.168.10.10
dns01.enterprise.local   A    192.168.10.20
fileserver.enterprise.local A  192.168.10.50
www.enterprise.local     CNAME fileserver.enterprise.local

Forwarders: 8.8.8.8, 8.8.4.4
```

## 7. Security Testing Output

### ACL Hit Count Verification

```bash
# On Core Switch
show access-lists

Extended IP access list ADMIN_TO_ENG
    10 permit tcp 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255 eq 80 (15 matches)
    20 permit tcp 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255 eq 443 (8 matches)
    30 deny ip any any (2 matches)
```

### Port Security Violation Output

```bash
# On Access Switch
show port-security

Secure Port  MaxSecureAddr  CurrentAddr  SecurityViolation  Security Action
                (Count)        (Count)      (Count)
      Fa0/1              2            2                  0            Shutdown
```

## 8. Real-Time Monitoring

### Using Packet Tracer's Real-Time Mode

1. **Stay in Real-Time mode** (default)
2. **Send continuous pings** from Command Prompt
3. **Watch the packet counters** increment
4. **Monitor LED activity** on devices

### Packet Capture Analysis

1. **Add a packet** between two devices
2. **Click the packet** to see details
3. **Examine OSI layer information**
4. **Verify packet headers and payloads**

## 9. Troubleshooting Output

### Common Error Messages and Solutions

**"Destination host unreachable"**
```
C:\> ping 192.168.30.100
Ping request could not find host 192.168.30.100.
```
**Solution:** Check routing table and ACL configuration

**"Request timed out"**
```
C:\> ping 192.168.20.100
Request timed out.
Request timed out.
```
**Solution:** Check interface status and connectivity

**"Access denied"**
```
C:\> ping 192.168.10.100
Access denied.
```
**Solution:** ACL is blocking traffic (expected for guest network)

## 10. Documentation of Results

### Creating Output Screenshots

1. **Use Snipping Tool** or similar to capture CLI outputs
2. **Document test results** in a text file
3. **Create a verification checklist** with expected vs actual results

### Sample Verification Checklist

```
✓ Core Switch interfaces up
✓ All VLANs created and active
✓ OSPF neighbors established
✓ DHCP clients receiving addresses
✓ DNS resolution working
✓ Inter-VLAN routing functional
✓ Internet connectivity established
✓ Security policies enforced
✓ Guest network isolated
```

## 11. Advanced Output Analysis

### Performance Metrics

```bash
# Show interface statistics
show interfaces GigabitEthernet0/1

GigabitEthernet0/1 is up, line protocol is up
  Hardware is Gigabit Ethernet, address is 00d0.58ab.c8a1
  Internet address is 192.168.100.1/30
  5 minutes input rate 1000 bits/sec, 1 packets/sec
  5 minutes output rate 2000 bits/sec, 2 packets/sec
    1234 packets input, 123456 bytes
    5678 packets output, 234567 bytes
```

### OSPF Database Analysis

```bash
show ip ospf database

OSPF Router with ID (192.168.100.1)
                Router Link States (Area 0)

Link ID         ADV Router      Age  Seq#       Checksum Link count
192.168.100.1   192.168.100.1   123  0x80000012 0x00ABCD 5
192.168.100.2   192.168.100.2   456  0x80000034 0x00DEF0 3
```

This comprehensive guide will help you see and verify all aspects of your network implementation, from basic connectivity to advanced security policies.
