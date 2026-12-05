# Secure Enterprise Campus & Business Network Architecture

[![Cisco Packet Tracer](https://img.shields.io/badge/Simulated%20in-Cisco%20Packet%20Tracer-049FD9?style=for-the-badge&logo=cisco&logoColor=white)](topology/Secure_Company_Network.pkt)
[![Routing](https://img.shields.io/badge/Routing-OSPF%20%7C%20HSRP%20%7C%20Inter--VLAN-2ea44f?style=for-the-badge)](#architecture-overview)
[![Security](https://img.shields.io/badge/Security-Cisco%20ASA%205500--X%20%7C%20DMZ%20%7C%20SSHv2-critical?style=for-the-badge)](#security-controls)
[![Layer 2](https://img.shields.io/badge/Layer%202-LACP%20%7C%20VLANs%20%7C%20BPDU%20Guard-blueviolet?style=for-the-badge)](#vlan--segmentation-design)

A multi-tier, fault-tolerant enterprise network design and simulation built in **Cisco Packet Tracer** for a 600-employee, multi-floor organization (**Cytonn Innovation Ltd** case study). The architecture combines **dual-ISP WAN redundancy**, **dual Cisco ASA 5500-X perimeter firewalls with DMZ isolation**, **Layer 3 core redundancy (HSRP + LACP EtherChannel + OSPF)**, **department-level VLAN segmentation**, **centralized WLC wireless**, and **VoIP telephony**.

> **Project Context:** Developed as a Second-Year Information Technology (Computer Networks) mini-project at **Vidyalankar Institute of Technology (University of Mumbai)**, then cleaned up, sanitized, and documented with modular device configs for portfolio review.

---

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Key Technologies & Features](#key-technologies--features)
- [IP Addressing & Subnetting Summary](#ip-addressing--subnetting-summary)
- [VLAN & Segmentation Design](#vlan--segmentation-design)
- [Security Controls](#security-controls)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
- [Verification & Failover Testing](#verification--failover-testing)
- [Known Limitations & Future Improvements](#known-limitations--future-improvements)
- [Team & Credits](#team--credits)

---

## Architecture Overview

The network follows a **three-tier hierarchical enterprise model** (Access → Core/Distribution → Perimeter/WAN) engineered for zero single points of failure at the core and WAN edges:

```mermaid
flowchart TB
    CLOUD["External Cloud / Internet<br/>(8.0.0.0/8)"]
    ISP1["SEACOM ISP Router<br/>(20.20.20.0/30 | 105.100.50.0/29)"]
    ISP2["SAFARICOM ISP Router<br/>(30.30.30.0/30 | 197.200.100.0/29)"]

    FWL1["Cisco ASA FWL1<br/>INSIDE(100) | DMZ(70) | OUTSIDE(0)"]
    FWL2["Cisco ASA FWL2<br/>INSIDE(100) | OUTSIDE(0)"]
    DMZ["DMZ Server Farm (10.11.11.0/27)<br/>FTP | WEB | EMAIL | APP | NAS"]

    CORE1["CORE-SW1 (Catalyst 3850)<br/>HSRP + OSPF + SVI Routing"]
    CORE2["CORE-SW2 (Catalyst 3850)<br/>HSRP + OSPF + SVI Routing"]

    SRSW["Inside Server Switch (SR-SW)<br/>VLAN 90: DHCP | DNS | RADIUS"]
    WLC["WLC & Cisco Voice Gateway<br/>WLAN (VLAN 50) & VoIP (VLAN 70)"]
    DEPTS["5 Department Access Switches (Catalyst 2960)<br/>MK-SW | HR-SW | FIN-SW | AD-SW | ICT-SW<br/>(PCs, IP Phones, Lightweight APs)"]

    CLOUD --- ISP1
    CLOUD --- ISP2
    ISP1 --- FWL1
    ISP1 --- FWL2
    ISP2 --- FWL1
    ISP2 --- FWL2
    FWL1 --- DMZ
    FWL1 --- CORE1
    FWL1 --- CORE2
    FWL2 --- CORE1
    FWL2 --- CORE2
    CORE1 <== "LACP Port-Channel 1" ==> CORE2
    CORE1 --- SRSW
    CORE2 --- SRSW
    CORE1 --- WLC
    CORE2 --- WLC
    CORE1 --- DEPTS
    CORE2 --- DEPTS
```

> **Tip:** Export a high-resolution topology image from Packet Tracer (`File → Print → Print to File / Screenshot`) and save it as `assets/topology.png` so visitors can inspect the exact device layout directly on GitHub.

---

## Key Technologies & Features

| Domain | Technologies Implemented | Purpose |
| :--- | :--- | :--- |
| **WAN & Perimeter Security** | Dual ISPs, Dual Cisco ASA 5500-X, Floating Static Routes, Dynamic PAT/NAT | Redundant internet egress and stateful zone separation (`INSIDE`, `DMZ`, `OUTSIDE`) |
| **Routing & High Availability** | OSPF (Area 0, Process `35`), HSRP, Dual Catalyst 3850 Core Switches | Dynamic route convergence and sub-second default-gateway failover |
| **Switching & Loop Prevention** | 802.1Q Trunking, LACP (`802.3ad`) EtherChannel, STP PortFast & BPDU Guard | High-throughput core interconnect and access-layer loop/rogue-switch protection |
| **Segmentation** | VLANs `10`, `20`, `50`, `70`, `90`, `199` (Blackhole) | Traffic isolation across Management, Wired LAN, WLAN, VoIP, Servers, and unused ports |
| **Network Services** | Centralized DHCP (`ip helper-address`), DNS, RADIUS, FTP, Web, Email, APP, NAS | Automated IP allocation across VLANs and isolated internal vs. public-facing services |
| **Wireless & Telephony** | Cisco WLC + Lightweight Access Points (LAPs), Cisco Voice Gateway + IP Phones | Campus-wide Wi-Fi mobility (Option 43 discovery) and segmented Voice VLAN telephony |
| **Device Hardening** | SSHv2 (`RSA 1024`), VTY Standard ACL, `service password-encryption`, MOTD Banner | Encrypted remote administration restricted to the Management subnet |

---

## IP Addressing & Subnetting Summary

Full subnet details and point-to-point transit links are documented in [`docs/ADDRESSING_PLAN.md`](docs/ADDRESSING_PLAN.md).

| Segment | VLAN | Network / CIDR | Gateway (HSRP / Firewall) | Allocation Method |
| :--- | :---: | :--- | :--- | :--- |
| **Management** | `10` | `192.168.10.0/24` | `192.168.10.1` | DHCP (`MGTpool`) / Static switches |
| **Wired LAN** | `20` | `172.16.0.0/16` | `172.16.0.1` | DHCP (`LANpool`) |
| **Wireless LAN** | `50` | `10.20.0.0/16` | `10.20.0.1` | DHCP (`WLANpool`, WLC `10.20.0.10`) |
| **VoIP** | `70` | `172.30.0.0/16` | `172.30.0.1` | Voice VLAN + Cisco Voice Gateway |
| **Inside Servers** | `90` | `10.11.11.32/27` | `10.11.11.33` | Static (`RADIUS .36`, `DNS .37`, `DHCP .38`) |
| **DMZ Servers** | — | `10.11.11.0/27` | `10.11.11.1` (FWL1) | Static (`FTP .10`, `WEB .11`, `EMAIL .12`, `APP .13`, `NAS .14`) |
| **Unused Ports** | `199` | — | — | Blackhole VLAN (`shutdown`) |

---

## VLAN & Segmentation Design

Each of the 5 departmental switches (`MK-SW`, `HR-SW`, `FIN-SW`, `AD-SW`, `ICT-SW`) enforces consistent port assignments:

- **Uplinks (`fa0/1–2`)**: 802.1Q Trunks to `CORE-SW1` and `CORE-SW2`.
- **Workstations (`fa0/3`, `fa0/7`)**: Access `VLAN 20` (`LAN`) with PortFast + BPDU Guard.
- **IP Phones (`fa0/4`, `fa0/6`)**: Voice `VLAN 70` (`VOIP`) with PortFast + BPDU Guard.
- **Access Points (`fa0/5`)**: Access `VLAN 50` (`WLAN`) with PortFast + BPDU Guard.
- **Spare Ports (`fa0/8–24`, `gig0/1–2`)**: Assigned to `VLAN 199` (`BLACKHOLE`) and administratively `shutdown`.

---

## Security Controls

1. **Three-Zone Firewall Isolation (Cisco ASA 5500-X):**
   - `INSIDE1` / `INSIDE2` (`security-level 100`)
   - `DMZ` (`security-level 70`)
   - `OUTSIDE1` / `OUTSIDE2` (`security-level 0`)
2. **Encrypted Management Plane:**
   - Telnet disabled (`transport input ssh` only), SSHv2 enabled with local authentication and `access-class 1 in` on VTY lines.
3. **Layer 2 Port Hardening:**
   - Unused interfaces moved to blackhole `VLAN 199` and shut down.
   - `spanning-tree portfast` and `spanning-tree bpduguard enable` configured on access ports to prevent unauthorized bridge topology changes.
4. **Sanitized Repository Credentials:**
   - Personal and default lab credentials from original draft notes have been replaced with `<PLACEHOLDER>` tokens in [`configs/`](configs/).

---

## Repository Structure

```text
secure-company-network/
├── README.md                          # Project overview, architecture, and setup guide
├── LICENSE                            # MIT License
├── .gitignore                         # Ignores temporary Packet Tracer / OS files
├── assets/                            # Exported topology diagrams & verification screenshots
├── topology/
│   └── Secure_Company_Network.pkt     # Cisco Packet Tracer simulation file
├── configs/
│   ├── 01-access-switches.ios         # L2 switch hardening, VLANs, PortFast/BPDU Guard
│   ├── 02-core-switches.ios           # Catalyst 3850 LACP, SVIs, HSRP, DHCP relay, OSPF
│   ├── 03-isp-and-cloud-routers.ios   # Dual ISP + Cloud router OSPF configuration
│   ├── 04-asa-firewalls.cfg           # Cisco ASA zones, static routes, OSPF, NAT, ACLs
│   └── 05-dhcp-and-servers.md         # Inside/DMZ static IPs and DHCP pool definitions
└── docs/
    ├── ADDRESSING_PLAN.md             # Corrected CIDR subnetting & transit link reference
    └── ERRATA_AND_IMPROVEMENTS.md     # Config/report audit notes & recommended upgrades
```

---

## Getting Started

### Prerequisites
- **Cisco Packet Tracer** (v8.2+ recommended; older versions may not open `.pkt` files saved in newer releases).

### Opening the Simulation
1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/secure-company-network.git
   cd secure-company-network
   ```
2. Open [`topology/Secure_Company_Network.pkt`](topology/Secure_Company_Network.pkt) in Cisco Packet Tracer.
3. Wait ~30–60 seconds (or use Packet Tracer's **Fast Forward Time** button) for STP, LACP, HSRP, and OSPF adjacencies to converge.

---

## Verification & Failover Testing

Use the following IOS/ASA CLI commands inside Packet Tracer to validate the deployment:

```cisco
! On CORE-SW1 / CORE-SW2
show etherchannel summary          ! Confirm Port-channel 1 (SU / P) via LACP
show standby brief                 ! Verify Active/Standby HSRP roles per VLAN
show ip ospf neighbor              ! Confirm Full adjacencies with ASA firewalls & core peer
show ip route                      ! Verify OSPF-learned WAN/DMZ/VLAN routes

! On FWL1 / FWL2 (Cisco ASA)
show interface ip brief            ! Verify INSIDE, DMZ, OUTSIDE interfaces up/up
show ospf neighbor                 ! Verify OSPF neighbors with Core Switches & ISPs
show xlate                         ! Verify dynamic PAT translations for LAN/WLAN/DMZ

! End-to-End Tests (from Department PCs)
ipconfig /all                      ! Verify DHCP IP, gateway (HSRP VIP), and DNS (10.11.11.37)
ping 10.11.11.11                   ! Reachability to DMZ Web Server
ping 8.8.8.8                       ! Reachability to external Cloud network via dual-ISP NAT
```

---

## Known Limitations & Future Improvements

As part of a post-project technical audit (see [`docs/ERRATA_AND_IMPROVEMENTS.md`](docs/ERRATA_AND_IMPROVEMENTS.md)), several production-readiness gaps were identified and documented:

- **ASA ACL Granularity:** The lab `RES` ACL permits `tcp any any eq 80/53` inbound on `OUTSIDE` for testing; in production, destination should be locked down strictly to specific DMZ server IPs (`10.11.11.10–14`).
- **Per-Host SSH ACL:** VTY `access-list 1` permits the full `192.168.10.0/24` Management subnet; tightening this to a dedicated jump host `/32` IP enforces strict least privilege.
- **VoIP & WLC CLI Documentation:** Voice Gateway dial-peers / `ephone` settings and WLC GUI screenshots should be exported into `configs/` for complete reproducibility.
- **Next Steps (Automation):** Export running configs and write a Python (**Netmiko** / **NAPALM**) validation script or port the topology to **GNS3 / Containerlab** for real-image testing.

---

## Team & Credits

- **Vighnesh Somnath Waman**
- **Maheshwaree Sanjay Talekar**
- **Prajyot Mohan Ghanekar**
- **Project Guide:** Prof. Kanchan Dhuri — *Department of Information Technology, Vidyalankar Institute of Technology, Mumbai*

### Original Case Study & Learning References
- Gurutech Networks — Enterprise Network Design Case Study ([Project 13](https://gurutechnetworks.otombenard.com/assetsProject/project13))
- Packet Tracer Enterprise Lab Walkthrough ([YouTube Reference](https://youtu.be/Cbv95OxT1FM))

---

## License

This repository is licensed under the [MIT License](LICENSE).
