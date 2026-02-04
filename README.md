# Apex Corp Enterprise Network

Enterprise network design implementing Hub-and-Spoke topology with OSPF routing, VLANs, and centralized services across four sites using Cisco Packet Tracer.

![Cisco](https://img.shields.io/badge/Cisco-Packet_Tracer_8.2-1BA0D7?logo=cisco)
![OSPF](https://img.shields.io/badge/Routing-OSPF-success)
![VLANs](https://img.shields.io/badge/VLANs-3-orange)

## Table of Contents

- [About](#about)
- [What's Inside](#whats-inside)
- [Network Design](#network-design)
- [Quick Start](#quick-start)
- [Configuration Files](#configuration-files)
- [Security Implementation](#security-implementation)
- [Testing](#testing)
- [Documentation](#documentation)
- [Author](#author)
- [License](#license)

## About

This repository contains a complete enterprise network simulation for a multi-site organization. The network spans 4 cities with centralized services, dynamic routing, and security controls.

**Academic Project** - CS373L Computer Networks Lab, UET Lahore

## What's Inside

```
📁 packet-tracer/    → Complete .pkt network file (ready to open)
📁 configs/          → Router & switch configurations  
📁 documentation/    → Full project report 
📁 screenshots/      → Network topology diagrams
```

## Network Design

**Topology:** Hub-and-Spoke (1 HQ + 3 Branches)  
**Sites:** Lahore (HQ), Karachi, Islamabad, Peshawar  
**Devices:** 30+ Devices

### Technologies

- **OSPF** - Dynamic routing protocol
- **VLANs** - 3 VLANs for traffic segmentation  
- **VLSM** - Optimized IP addressing (/30 for WAN, /24 for LAN)
- **DHCP** - Centralized + distributed IP assignment
- **DNS** - Internal name resolution (www.apex.com)
- **ACLs** - Zero Trust security (blocks Finance Server from branches)
- **WPA2** - Wireless encryption

### VLAN Structure

| VLAN | Network | Purpose |
|------|---------|---------|
| 10 | 172.16.10.0/24 | Management |
| 20 | 172.16.20.0/24 | Operations |
| 50 | 172.16.50.0/24 | Servers |

## Quick Start

### Prerequisites
- Cisco Packet Tracer 8.2+

### Usage

1. Clone the repo
   ```bash
   git clone https://github.com/yourusername/apex-corp-enterprise-network.git
   ```

2. Open `packet-tracer/finalCN_project.pkt` in Cisco Packet Tracer

3. Test connectivity from any PC:
   ```
   ping 172.16.10.2
   nslookup www.apex.com
   ```

4. Browse to `http://www.apex.com` for the web server

## Configuration Files

All device configs are in `/configs`:
- `HQ-Edge-Router.txt` - Main router with OSPF, DHCP, ACLs
- `Karachi-Router.txt`, `Islamabad-Router.txt`, `Peshawar-Router.txt` - Branch routers
- `HQ-Core-Switch.txt` - Core switch with VLAN config

## Security Implementation

**Extended ACL "BRANCH-SECURITY":**
```
✓ Allow Web (TCP/80)
✓ Allow DNS (UDP/53)  
✗ Block Finance Server (172.16.50.11)
✓ Permit other traffic
```

Applied inbound on all WAN interfaces to prevent branches from accessing sensitive financial data.

## Testing

All features tested and verified:
- ✅ OSPF routing (3/3 neighbors up)
- ✅ Inter-VLAN routing working
- ✅ DHCP assignment automatic
- ✅ DNS resolution functional
- ✅ ACL security enforced
- ✅ 100% connectivity across WAN

## Documentation

Complete technical documentation available in `documentation/project-report.pdf` including:
- Network design and architecture
- IP addressing scheme
- Configuration commands
- Testing methodology
- Results and analysis

## Author

**Muhammad Khubaib Asif** (2024-CS-06)  
University of Engineering and Technology, Lahore

**Supervisors:** Mam Ayesha Altaf, Ms. Zainab Batool

## License

MIT License - see [LICENSE](LICENSE)

---

⭐ Star this repo if you found it helpful!