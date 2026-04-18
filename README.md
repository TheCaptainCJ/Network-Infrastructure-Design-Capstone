# 🌐 Network Infrastructure Documentation and Design

A complete enterprise network infrastructure project designed and documented for a simulated multi-site organization with headquarters in New York and branch offices in Texas and California. Includes full IP addressing scheme, physical and logical topology diagrams, device inventory, VLAN design, routing configuration, security policy, and disaster recovery planning.

---

## 📋 Project Summary

| Field | Detail |
|---|---|
| Scope | Multi-site enterprise network — 3 locations + virtual infrastructure |
| Sites | New York (HQ), Texas (Branch-2), California (Branch-3) |
| Domain | capstone.local |
| Routing Protocols | OSPF, EIGRP, BGP |
| Security | IPSec VPN tunnels, zone-based firewall, ACLs, SSH-only management |
| Servers | Windows Server (AD/DNS), Linux (Samba file server) |

---

## 🗺️ Network Topology

### Physical Sites

| Site | Role | Key Devices |
|---|---|---|
| New York | Headquarters (HQ) | R1, vSwitch4, vSwitch6, Linux Server, PC1 |
| Texas | Branch-2 | R2, vSwitch7, Windows Server 2, PC2 |
| California | Branch-3 | R3, vSwitch5, vSwitch8, Windows Server 1, PC3 |
| Virtual/ISP | Internet simulation | ISP router, vSwitch1-3, Switch3 |

### Routing Architecture

- **OSPF Area 0** — Core routing between all sites via ISP
- **EIGRP** — Internal routing within VRF instances
- **BGP AS 65535** — Inter-VRF route redistribution
- **IPSec VPN** — Encrypted tunnels between all branch routers and ISP

---

## 📡 IP Addressing Scheme

### WAN Links (ISP to Branch Routers)

| Link | Subnet | Router A | Router B |
|---|---|---|---|
| ISP → HQ (R1) | 10.82.44.192/29 | .193 | .194 |
| ISP → Branch-3 (R3) | 10.82.44.200/29 | .201 | .202 |
| ISP → Branch-2 (R2) | 10.82.44.208/29 | .209 | .210 |

### LAN Segments

| Site | Subnet | Gateway | Hosts |
|---|---|---|---|
| New York LAN | 10.82.44.64/26 | 10.82.44.65 | PC1 (.66), Linux Server (.90) |
| Texas LAN | 10.82.44.128/27 | 10.82.44.129 | PC2 (.130), Windows Server 2 (.144) |
| California LAN | 10.82.44.160/27 | 10.82.44.162 | PC3 (.161), Windows Server 1 (.164) |

### IPv6

Dual-stack configuration with ULA prefixes (FD03::/124 ranges) on all router interfaces and SLAAC for automatic host addressing.

---

## 🔐 Security Configuration

### IPSec VPN

All branch-to-HQ and branch-to-ISP traffic is encrypted using:
- **IKE Policy:** AES-256 encryption, SHA-512 hashing, DH Group 24
- **Transform Set:** ESP-AES-256 with ESP-SHA512-HMAC in tunnel mode
- **Authentication:** Pre-shared key

### Zone-Based Firewall

Each router implements zone-based policy with three security zones:

| Zone | Description |
|---|---|
| INSIDE | Internal LAN — capstone.local |
| OUTSIDE | Internet / WAN |
| DMZ | Restricted network segment |

### Access Control

- SSH version 2 only for all management access
- ACLs restricting inter-site traffic to defined host pairs
- Banner motd configured on all devices

---

## 🖥️ Device Inventory

### Routers

| Hostname | Model | Serial | Site |
|---|---|---|---|
| ISP | CSR1000V | 9VKLYRR7D3X | Virtual |
| HQ | CSR1000V | 9KDE15AICAQ | New York |
| Texas (Branch-2) | CSR1000V | 9J8PBBF3X02 | Texas |
| California (Branch-3) | CSR1000V | 9J2TH7JSMUV | California |

### Servers and Workstations

| Hostname | OS | IP | Site |
|---|---|---|---|
| PC1NewYork.capstone.local | Windows 10 | 10.82.44.66 | New York |
| PC2Texas.capstone.local | Windows 10 | 10.82.44.130 | Texas |
| PC3California.capstone.local | Windows 10 | 10.82.44.161 | California |
| WindowsServer1.capstone.local | Windows Server 2016 | 10.82.44.164 | California |
| WindowsServer2.capstone.local | Windows Server 2016 | 10.82.44.144 | Texas |
| linux.capstone.local | RHEL 8 | 10.82.44.90 | New York |

---

## 📄 Documentation Included

- IP addressing table (all interfaces, IPv4 and IPv6)
- Logical topology diagram
- Physical topology diagram
- Rack diagrams (New York, Texas, California, Virtual)
- Device inventory with serial numbers
- Full router configurations (ISP, HQ, Branch-2, Branch-3)
- Linux Samba server configuration
- Network security policy
- User acceptable use policy
- Exigency and disaster recovery planning

---

## 🛠️ Skills Demonstrated

- Enterprise network design and IP addressing
- Multi-site OSPF, EIGRP, and BGP routing
- IPSec VPN tunnel configuration
- Zone-based firewall policy design
- Active Directory and DNS integration
- Linux Samba file server configuration
- Network documentation to professional standards
- Disaster recovery and business continuity planning

---

## 👨‍💻 Author

**Christopher O'Keefe**
IT Professional | Cybersecurity BAS | CompTIA A+ | ISC2 CC
[LinkedIn](https://linkedin.com/in/christopherokeefe93) | [GitHub](https://github.com/TheCaptainCJ)

> ⚠️ This project was designed in a simulated academic environment using Cisco Packet Tracer and VMware. All credentials shown in configurations have been changed or are fictional.
