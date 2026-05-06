# Smart-University-Network-Design
A hierarchical network design for a smart university campus using Cisco Packet Tracer.

![Network Topology](./Topology.png)

## Project Overview
A robust, hierarchical network design (Core, Distribution, Access) serving three distinct physical locations: Engineering, Medicine, and Administration.

### Key Technologies Deployed
1. **Routing:** Dynamic Dual-Stack routing utilizing OSPFv2 (IPv4) and OSPFv3 (IPv6) across all multi-layer switches.
2. **Switching:** Strict Layer 2 isolation using VLANs and 802.1Q Trunking.
3. **IP Management:** Centralized DHCP pools with IPv4 IP-Helper addresses and IPv6 SLAAC for stateless auto-configuration.
4. **Internet Edge:** Network Address Translation (NAT) enabled at the EDGE router for secure external ISP communication.
5. **Smart Campus (IoT):** Fully integrated and centralized IoT management via a dedicated server, utilizing customized DNS records for seamless access across all facilities.

## Central IP Addressing Map

### 1. Central Servers
* **DNS / DHCP Server:** 192.168.100.10 (IPv6 DNS: 2001:db8:acad:100::10)
* **WEB Server:** 192.168.100.11 (www.university.edu)
* **IoT Server:** 192.168.100.12 (www.iot.com)

### 2. Building Subnets & Gateways
* **ADMIN Building:** Data (VLAN 60): 192.168.60.0/24 | IoT (VLAN 70): 192.168.70.0/24
* **ENG Building:** Data (VLAN 10): 192.168.10.0/24 | IoT (VLAN 30): 192.168.30.0/24
* **MED Building:** Data (VLAN 40): 192.168.40.0/24 | IoT (VLAN 50): 192.168.50.0/24

### 3. Core Routing & WAN (Point-to-Point)
* **CORE1 to CORE2:** 10.0.0.28/30
* **CORE2 to ADMIN:** 10.0.0.20/30
* **EDGE to ISP:** 209.165.200.224/30
