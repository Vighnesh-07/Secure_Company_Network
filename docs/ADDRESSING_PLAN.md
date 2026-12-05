# IP Addressing & Subnetting Plan

This document provides the **verified and corrected** CIDR subnetting table and point-to-point transit links for the `Secure_Company_Network` topology.

---

## 1. Campus & Server Subnets

| # | Segment | VLAN ID | Network / CIDR | Subnet Mask | Usable Host Range | Default Gateway (VIP / FW) | Broadcast Address |
| :-: | :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **Management** | `10` | `192.168.10.0/24` | `255.255.255.0` | `192.168.10.1 – 192.168.10.254` | `192.168.10.1` | `192.168.10.255` |
| 2 | **WLAN** | `50` | `10.20.0.0/16` | `255.255.0.0` | `10.20.0.1 – 10.20.255.254` | `10.20.0.1` | `10.20.255.255` |
| 3 | **Wired LAN** | `20` | `172.16.0.0/16` | `255.255.0.0` | `172.16.0.1 – 172.16.255.254` | `172.16.0.1` | `172.16.255.255` |
| 4 | **VoIP** | `70` | `172.30.0.0/16` | `255.255.0.0` | `172.30.0.1 – 172.30.255.254` | `172.30.0.1` | `172.30.255.255` |
| 5 | **DMZ** | — | `10.11.11.0/27` | `255.255.255.224` | `10.11.11.1 – 10.11.11.30` | `10.11.11.1` (FWL1) | `10.11.11.31` |
| 6 | **Inside Servers** | `90` | `10.11.11.32/27` | `255.255.255.224` | `10.11.11.33 – 10.11.11.62` | `10.11.11.33` | `10.11.11.63` |

---

## 2. Point-to-Point Transit & WAN Links

| Link | Network / CIDR | Subnet Mask | Purpose |
| :--- | :--- | :--- | :--- |
| **Cloud / Internet** | `8.0.0.0/8` | `255.0.0.0` | Simulated external public internet services |
| **ISP1 (SEACOM) ↔ Cloud** | `20.20.20.0/30` | `255.255.255.252` | Primary WAN transit |
| **ISP2 (SAFARICOM) ↔ Cloud** | `30.30.30.0/30` | `255.255.255.252` | Secondary WAN transit |
| **ISP1 ↔ FWL1** | `105.100.50.0/30` | `255.255.255.252` | SEACOM public transit to FWL1 `OUTSIDE1` |
| **ISP1 ↔ FWL2** | `105.100.50.4/30` | `255.255.255.252` | SEACOM public transit to FWL2 `OUTSIDE1` |
| **ISP2 ↔ FWL2** | `197.200.100.0/30` | `255.255.255.252` | Safaricom public transit to FWL2 `OUTSIDE2` |
| **ISP2 ↔ FWL1** | `197.200.100.4/30` | `255.255.255.252` | Safaricom public transit to FWL1 `OUTSIDE2` |
| **FWL1 ↔ CORE-SW1** | `10.2.2.0/30` | `255.255.255.252` | Inside routed link (`FWL1 INSIDE1`) |
| **FWL2 ↔ CORE-SW1** | `10.2.2.4/30` | `255.255.255.252` | Inside routed link (`FWL2 INSIDE1`) |
| **FWL1 ↔ CORE-SW2** | `10.2.2.8/30` | `255.255.255.252` | Inside routed link (`FWL1 INSIDE2`) |
| **FWL2 ↔ CORE-SW2** | `10.2.2.12/30` | `255.255.255.252` | Inside routed link (`FWL2 INSIDE2`) |
