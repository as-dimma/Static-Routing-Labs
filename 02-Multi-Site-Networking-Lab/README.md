# Multi-Branch Enterprise Network Implementation

## Project Overview

This project involved designing, configuring, securing and troubleshooting a multi-branch enterprise network for a fictional company, TechWorld Solutions.

The company operates from three locations: Lagos (Headquarters), Abuja and Port Harcourt. The network was designed to enable communication between branches while maintaining departmental segmentation and restricting guest access to internal company resources.

The implementation was carried out using Cisco Packet Tracer.

## Network Topology

![Network Topology](topology/network-topology.png)

### Network Components

- 3 Cisco routers
- 3 Cisco switches
- 9 PCs
- 1 Server (DHCP/DNS/HTTP)
- 1 Wireless Access Point
- 2 Wireless clients

## IP Addressing Scheme

### Lagos Headquarters

| Department | VLAN | Network | Default Gateway |
|---|---|---|---|
| IT | 10 | 192.168.50.0/26 | 192.168.50.1 |
| HR | 20 | 192.168.50.64/26 | 192.168.50.1 |
| Finance | 30 | 192.168.50.128/26 | 192.168.50.1 |
| Guest Wi-Fi | 40 | 192.168.50.192/26 | 192.168.50.1 |

### Branch Offices

| Location | Network | Default Gateway |
|---|---|---|
| Abuja | 192.168.60.0/24 | 192.168.60.1 |
| Port Harcourt | 192.168.70.0/24 | 192.168.70.1 |

### WAN Links

| Connection | Network |
|---|---|
| Lagos – Abuja | 10.0.12.0/30 |
| Lagos – Port Harcourt | 10.0.13.0/30 |
| Abuja – Port Harcourt | 10.0.23.0/30 |

## Technologies and Concepts Implemented

### 1. Basic Device Configuration
- Router and switch hostname configuration.
- Console and enable password configuration.
- Interface configuration and IP addressing.

### 2. VLANs and Inter-VLAN Routing
- Created and configured departmental VLANs.
- Assigned switch ports to appropriate VLANs.
- Configured trunk links.
- Implemented router-on-a-stick using IEEE 802.1Q encapsulation.

### 3. Routing
- Configured static routes to establish communication between branches.
- Replaced static routing with single-area OSPF (Area 0).
- Configured OSPF across the three routers.
- Verified OSPF neighbour relationships and routing tables.

### 4. Wireless Networking
- Configured a wireless access point and SSID.
- Connected wireless clients to the network.
- Verified wireless connectivity and IP address allocation.

### 5. Troubleshooting
Practised identifying and resolving network configuration issues involving:
- Incorrect IP addressing.
- Failed trunk links.
- OSPF neighbour adjacency.
- DHCP allocation.
- ACL traffic restrictions.

## Verification and Testing

The following tests were performed to verify network functionality:
- [ ] Inter-VLAN communication.
- [ ] Connectivity between the three branch offices.
- [ ] Automatic IP address allocation through DHCP.
- [ ] Internal DNS resolution.
- [ ] OSPF neighbour adjacency.
- [ ] Dynamic route propagation.
- [ ] Guest network isolation.
- [ ] Wireless client connectivity.
- [ ] ACL permit and deny behaviour.

Screenshots of the configurations and verification results are available in the `screenshots/` directory.

## Key Learning Outcomes

Through this project, I gained practical experience in:

- Designing a multi-site enterprise network.
- Implementing network segmentation using VLANs.
- Configuring inter-VLAN routing.
- Understanding the differences between static and dynamic routing.
- Implementing OSPF for dynamic route propagation.
- Configuring DHCP and DNS services.
- Applying ACLs to enforce network access policies.
- Troubleshooting common enterprise networking issues.

## Tools Used

- Cisco Packet Tracer
- Cisco IOS CLI

## Project Files

The Packet Tracer project file is available in the `packet-tracer/` directory.

---

**Project Type:** CCNA Revision / Practical Networking Lab  
**Network Scope:** Multi-Branch Enterprise Network  
**Status:** Completed
