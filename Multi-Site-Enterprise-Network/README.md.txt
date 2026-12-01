# Multi-Site Enterprise Network Design & Implementation

**Cisco Packet Tracer | OSPF | VLAN | DHCP | NAT/PAT | IPsec VPN**

## Project Overview

This project demonstrates the design and implementation of a multi-site enterprise network using Cisco Packet Tracer.

The network connects a Head Office (HQ), two branch offices (BR1 and BR2), and an ISP network. It provides communication between different departments and branch locations, dynamic routing, secure site-to-site VPN connectivity, and centralized Internet access through NAT/PAT.

The project was configured and tested using Cisco IOS command-line interfaces in a simulated network environment.

## Network Architecture

The network consists of:

- **Head Office (HQ):** Three departmental VLANs for HR, IT, and Sales.
- **Branch Office 1 (BR1):** Separate branch LAN.
- **Branch Office 2 (BR2):** Separate branch LAN.
- **ISP Network:** Provides simulated Internet connectivity.
- **Internet Server:** Used to test external connectivity.

## Technologies Used

| Technology | Purpose |
|---|---|
| Cisco Packet Tracer | Network simulation |
| VLAN | Departmental network segmentation |
| Inter-VLAN Routing | Communication between HQ VLANs |
| DHCP | Automatic IP address allocation |
| OSPF | Dynamic routing between network locations |
| Multi-Area OSPF | Routing across multiple OSPF areas |
| NAT/PAT | Private-to-public IP address translation |
| IPsec VPN | Secure HQ-to-branch communication |
| ACLs | Traffic selection and NAT exemption |
| Cisco IOS CLI | Router and switch configuration |

## IP Addressing Scheme

### HQ Departmental VLANs

| Department | VLAN ID | Network | Gateway |
|---|---:|---|---|
| HR | 10 | 192.168.10.0/24 | 192.168.10.1 |
| IT | 20 | 192.168.20.0/24 | 192.168.20.1 |
| Sales | 30 | 192.168.30.0/24 | 192.168.30.1 |

### Branch Networks

| Location | Network | Gateway |
|---|---|---|
| Branch 1 | 192.168.40.0/24 | 192.168.40.1 |
| Branch 2 | 192.168.50.0/24 | 192.168.50.1 |

### WAN and ISP Connections

| Connection | Network | IP Addresses |
|---|---|---|
| HQ – BR1 | 10.0.0.0/30 | HQ: 10.0.0.1, BR1: 10.0.0.2 |
| HQ – BR2 | 10.0.0.4/30 | HQ: 10.0.0.5, BR2: 10.0.0.6 |
| HQ – ISP | 203.0.113.0/30 | HQ: 203.0.113.1, ISP: 203.0.113.2 |
| ISP LAN | 198.51.100.0/24 | ISP: 198.51.100.1, Server: 198.51.100.10 |

## Key Implementations

### 1. VLAN Configuration
- Created separate VLANs for HR, IT, and Sales departments.
- Assigned switch ports to the appropriate VLANs.
- Configured trunking between the HQ switch and router.
- Implemented inter-VLAN routing using router subinterfaces.

### 2. DHCP Configuration
- Configured DHCP pools for HQ departmental VLANs and both branch networks.
- Enabled automatic IP address allocation.
- Verified DHCP bindings on the routers.

### 3. OSPF Dynamic Routing
- Configured OSPF on HQ, BR1, and BR2.
- Implemented multiple OSPF areas.
- Configured router IDs and network advertisements.
- Verified OSPF neighbor relationships and learned routes.

### 4. NAT/PAT Configuration
- Configured NAT overload at the Head Office.
- Enabled Internet access for HQ and branch LAN networks through the HQ-ISP connection.
- Configured ACLs to exempt inter-site VPN traffic from NAT.
- Verified translations using NAT commands.

### 5. Site-to-Site IPsec VPN
- Configured IPsec VPN tunnels between HQ and BR1, and HQ and BR2.
- Configured IKE Phase 1 policies and pre-shared keys.
- Configured AES encryption and SHA-based authentication.
- Created crypto ACLs and crypto maps.
- Verified VPN security associations and IPsec traffic counters.

## Testing and Verification

The following tests were performed successfully:

| Test | Expected Result | Status |
|---|---|---|
| HQ to BR1 connectivity | Successful ping | Passed |
| HQ to BR2 connectivity | Successful ping | Passed |
| BR1 to BR2 connectivity | Successful ping | Passed |
| BR2 to Internet Server | Successful ping | Passed |
| HR VLAN to BR2 | Successful ping | Passed |
| IT VLAN to BR2 | Successful ping | Passed |
| Sales VLAN to BR2 | Successful ping | Passed |
| OSPF neighbor verification | Neighbors established | Passed |
| IPsec VPN verification | Active security associations | Passed |
| NAT translation verification | Private IP translated | Passed |

## Project Screenshots

The `Screenshots` folder contains evidence of the network configuration and testing, including:

- Complete network topology
- VLAN and inter-VLAN routing configuration
- DHCP bindings
- OSPF neighbors and routing table
- IPsec VPN security associations
- NAT statistics and translations
- Connectivity test results

## Repository Structure

```text
Multi-Site-Enterprise-Network/
│
├── Multi-Site Network with OSPF, NAT, and VPN---1.pkt
│
├── Project-Output/
│   ├── 01_topology.png
│   ├── 02_vlan_configuration.png
│   ├── 03_inter_vlan_routing.png
│   ├── 04_dhcp_bindings.png
│   ├── 05_ospf_neighbors.png
│   ├── 06_ospf_routes.png
│   ├── 07_vpn_isakmp.png
│   ├── 08a_vpn_ipsec_br1.png
│   ├── 08b_vpn_ipsec_br2.png
│   ├── 09_nat_statistics.png
│   ├── 10_nat_translation.png
│   ├── 11a_HQ_to_BR1.png
│   ├── 11b_HQ_to_BR2.png
│   ├── 11c_BR1_to_BR2.png
│   ├── 11d_BR2_to_Internet.png
│   ├── 12a_HR_to_BR2.png
│   ├── 12b_IT_to_BR2.png
│   └── 12c_Sales_to_BR2.png
│
│
└── README.md
```

## Learning Outcomes

Through this project, I gained practical experience in:

- Designing multi-site enterprise network topologies.
- Configuring VLANs and inter-VLAN routing.
- Implementing DHCP and IP address management.
- Configuring multi-area OSPF routing.
- Implementing NAT/PAT for Internet connectivity.
- Establishing and verifying site-to-site IPsec VPN tunnels.
- Troubleshooting network connectivity using Cisco IOS commands.
- Validating network configurations through simulation and testing.

## Conclusion

Successfully designed, configured, and tested a simulated multi-site enterprise network connecting a Head Office and two branch offices.

The project demonstrates practical knowledge of enterprise network design, dynamic routing, network segmentation, secure VPN communication, and centralized Internet connectivity.

**Tools:** Cisco Packet Tracer | Cisco IOS CLI

**Project Type:** Networking / Enterprise Network Simulation