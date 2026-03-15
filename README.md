# 🌐 Enterprise Network Infrastructure Project

![Network Diagram](Screenshots/network-topology.png)

![Cisco](https://img.shields.io/badge/Cisco-Packet%20Tracer-blue?style=for-the-badge)
![VLAN](https://img.shields.io/badge/VLAN-4%20Departments-green?style=for-the-badge)
![OSPF](https://img.shields.io/badge/OSPF-Routing-orange?style=for-the-badge)
![Security](https://img.shields.io/badge/Security-ACLs%20%26%20Port%20Security-red?style=for-the-badge)

## 🚀 Project Overview

This repository contains a full **enterprise network infrastructure implementation** built in **Cisco Packet Tracer**. It demonstrates a realistic corporate network with multiple departments, VLAN segmentation, inter-VLAN routing, DHCP/DNS services, dynamic routing, and security controls.

---

## 📌 Table of Contents

1. [Project Goals](#project-goals)
2. [Network Architecture](#network-architecture)
3. [IP Addressing Scheme](#ip-addressing-scheme)
4. [Key Features](#key-features)
5. [Screenshots](#screenshots)
6. [Repository Structure](#repository-structure)
7. [How to Use](#how-to-use)
8. [Future Enhancements](#future-enhancements)

---

## 🎯 Project Goals

- Design a scalable enterprise network architecture
- Demonstrate VLAN segmentation and inter-VLAN routing
- Configure DHCP/DNS services for automated address and name resolution
- Apply security policies using ACLs and port security
- Implement routing using OSPF and static routes
- Validate connectivity and policy enforcement through testing

---

## 🌐 Network Architecture

### Topology Overview

The environment includes:

- **Core Layer**: Layer 3 switch for inter-VLAN routing
- **Distribution Layer**: Access switches for departmental connections
- **Access Layer**: End-user devices and servers
- **Services Layer**: DHCP/DNS and application servers

### Department Segmentation

- **VLAN 10** - Administration
- **VLAN 20** - Engineering
- **VLAN 30** - Human Resources
- **VLAN 99** - Guest Network (isolated internet-only access)

---

## 🧭 IP Addressing Scheme

### VLAN Subnets

| VLAN | Department      | Network         | Gateway      | DHCP Range                    |
| ---- | --------------- | --------------- | ------------ | ----------------------------- |
| 10   | Administration  | 192.168.10.0/24 | 192.168.10.1 | 192.168.10.100–192.168.10.200 |
| 20   | Engineering     | 192.168.20.0/24 | 192.168.20.1 | 192.168.20.100–192.168.20.200 |
| 30   | Human Resources | 192.168.30.0/24 | 192.168.30.1 | 192.168.30.100–192.168.30.200 |
| 99   | Guest Network   | 192.168.99.0/24 | 192.168.99.1 | 192.168.99.100–192.168.99.200 |

### Infrastructure Addresses

| Device      | Interface | IP Address    | Purpose                |
| ----------- | --------- | ------------- | ---------------------- |
| Core Switch | VLAN 10   | 192.168.10.1  | Administration Gateway |
| Core Switch | VLAN 20   | 192.168.20.1  | Engineering Gateway    |
| Core Switch | VLAN 30   | 192.168.30.1  | HR Gateway             |
| Core Switch | VLAN 99   | 192.168.99.1  | Guest Gateway          |
| DHCP Server | Static    | 192.168.10.10 | DHCP Service           |
| DNS Server  | Static    | 192.168.10.20 | DNS Service            |
| Router      | G0/0      | 203.0.113.1   | Internet Connection    |

---

## ⭐ Key Features Implemented

### 1. Network Segmentation

- VLAN configuration for department isolation
- Access control (port security) and broadcast domain separation

### 2. Inter-VLAN Routing

- Layer 3 switching with SVIs for each VLAN
- Routing with OSPF and static routes for internet connectivity

### 3. Network Services

- DHCP service for automated IP assignment
- DNS service for internal name resolution and internet forwarding

### 4. Security Implementation

- Access Control Lists (ACLs) to enforce policy boundaries
- Port security (MAC filtering) on access ports
- Guest network isolation (internet-only access)

### 5. Dynamic Routing

- OSPF for internal routing
- Static routes for the internet gateway
- Route redistribution between OSPF and static routes

---

## 📸 Screenshots & Verification

> 📸 **Lab Verification Results** - All screenshots below demonstrate successful implementation and testing of the network infrastructure.

### 🔧 Network Configuration Verification

| Component | Screenshot | Description |
|-----------|-------------|-------------|
| **VLAN Setup** | ![VLAN Brief](Screenshots/vlan_brief.png) | All 4 departmental VLANs (10,20,30,99) created and active |
| **Interface Status** | ![Interfaces](Screenshots/interfaces.png) | All switch interfaces operational and correctly configured |
| **Trunk Configuration** | ![Interface Trunk](Screenshots/interface_trunk.png) | Trunk links carrying correct VLAN traffic |
| **IP Interface Brief** | ![IP Interface Brief](Screenshots/ip_interface_breif.png) | SVI interfaces up with correct IP assignments |

### 🌐 Routing & Connectivity Testing

| Test Type | Screenshot | Result |
|------------|-------------|---------|
| **Routing Table** | ![IP Routes](Screenshots/ip_routes.png) | OSPF routes learned, static default route configured |
| **Ping Test** | ![Ping Test](Screenshots/ping-1.png) | ✅ Inter-VLAN connectivity successful |
| **DHCP Allocation** | ![DHCP IP Allocation](Screenshots/DHCP-ip-allocation.png) | ✅ Clients receiving IPs from correct pools |

### 🎯 Key Verification Points

- ✅ **VLAN Segmentation**: Departments properly isolated
- ✅ **Inter-VLAN Routing**: Communication where allowed, blocked where restricted  
- ✅ **DHCP Service**: All clients receiving proper IP assignments
- ✅ **Routing Protocol**: OSPF converged with all routes
- ✅ **Security Policies**: ACLs enforcing traffic restrictions
- ✅ **Internet Connectivity**: NAT working for all VLANs

---

## 🗂 Repository Structure

```
Enterprise-Network/
├── README.md                    # This file
├── configuration/
│   ├── core-switch-config.txt   # Core switch configuration
│   ├── access-switch-config.txt # Access switch configuration
│   ├── router-config.txt        # Edge router configuration
│   └── dhcp-dns-config.txt      # Server configurations
├── documentation/
│   ├── vlan-design.md           # VLAN implementation details
│   ├── routing-protocol.md      # Routing configuration
│   ├── security-policy.md       # ACL and security rules
│   └── testing-verification.md  # Test procedures
└── Screenshots/                 # Lab verification screenshots
    ├── DHCP-ip-allocation.png
    ├── interface trunk.png
    ├── interfaces.png
    ├── ip_interface_breif.png
    ├── ip_routes.png
    ├── ping-1.png
    └── vlan_brief.png
```

---

## ▶️ How to Use

### 🚀 Quick Start
1. **Open Packet Tracer**: Load `packet-tracer/enterprise-network.pkt`
2. **Review Topology**: Examine the network design and device connections
3. **Check Configurations**: Browse `configuration/` folder for device settings
4. **Run Tests**: Follow `documentation/testing-verification.md` for validation

### 📚 Learning Path
| Step | Document | Purpose |
|------|-----------|---------|
| 1️⃣ | `documentation/network-topology.md` | Understand design principles |
| 2️⃣ | `documentation/vlan-design.md` | Learn VLAN implementation |
| 3️⃣ | `configuration/core-switch-config.txt` | Apply core configurations |
| 4️⃣ | `documentation/security-policy.md` | Implement security controls |
| 5️⃣ | `OUTPUT_VERIFICATION_GUIDE.md` | Test and validate |

### 🛠️ Implementation Order
1. **Build Physical Topology** in Packet Tracer
2. **Configure Core Switch** with VLANs and routing
3. **Setup Access Switches** with port security
4. **Configure Edge Router** with NAT and OSPF
5. **Deploy DHCP/DNS Services**
6. **Test Connectivity** and security policies

---

## 🔮 Future Enhancements

- High availability (HSRP/VRRP) for gateway redundancy
- Wireless integration with access points and controllers
- VPN connectivity (site-to-site and remote access)
- Network monitoring (SNMP/syslog)
- Quality of Service (QoS) for critical applications

---

## 🏆 Project Highlights

| Feature | Implementation | Status |
|----------|----------------|---------|
| **Network Design** | Hierarchical 3-layer architecture | ✅ Complete |
| **VLAN Segmentation** | 4 departmental VLANs + Management | ✅ Complete |
| **Routing** | OSPF + Static routes + NAT | ✅ Complete |
| **Services** | DHCP + DNS servers | ✅ Complete |
| **Security** | ACLs + Port security + DHCP snooping | ✅ Complete |
| **Documentation** | Comprehensive guides + configs | ✅ Complete |
| **Testing** | Verification procedures + results | ✅ Complete |

---

## 🎓 Skills Demonstrated

### 🛠️ Technical Skills
- **Network Design**: Enterprise-grade topology planning
- **VLAN Implementation**: Network segmentation and broadcast control  
- **Routing Protocols**: OSPF configuration and static routing
- **Network Services**: DHCP and DNS server deployment
- **Security**: ACL implementation and access control
- **Troubleshooting**: Network connectivity verification

### 🏗️ System Engineering Competencies
- **Architecture Planning**: Scalable and maintainable network design
- **Integration**: Multiple technologies working cohesively
- **Security Best Practices**: Defense-in-depth security model
- **Documentation**: Comprehensive technical documentation
- **Testing**: Systematic verification procedures

---

## 📞 Contact & Information

**Project Type**: Enterprise Network Infrastructure  
**Target Role**: System Engineer / System Integration  
**Technologies**: Cisco IOS, VLAN, OSPF, DHCP, DNS, ACL, Packet Tracer  
**Completion Date**: March 2024  

---

<div align="center">

**🌟 Thank you for reviewing this enterprise network project! 🌟**

*This project demonstrates comprehensive networking skills suitable for System Engineer positions. Feel free to explore the configuration files and documentation for detailed implementation insights.*

</div>
