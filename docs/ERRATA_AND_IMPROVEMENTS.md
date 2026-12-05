# Technical Audit, Errata & Recommended Improvements

This checklist documents issues discovered in the original academic report and draft CLI notes, along with what was fixed in this repository and what you should still add from Packet Tracer.

---

## 1. Fixed in `configs/` and `docs/`

1. **FWL1 `GigabitEthernet1/3` Subnet Mask Typo:** Fixed `255.255.255.253` (invalid octet) → `255.255.255.252`.
2. **VLAN 10 HSRP Virtual IP Typo:** Fixed `standby 10 ip 192.168.0.1` → `192.168.10.1` so it matches `Vlan10` (`192.168.10.2/24`, `192.168.10.3/24`) and `MGTpool` (`192.168.10.1`).
3. **CLI Command Typo:** Fixed `LAN 10` → `VLAN 10` in the switch VLAN block.
4. **Subnetting Table Math Errors:**
   - **WLAN (`10.20.0.0/16`):** Fixed host range (`10.20.0.1 - 10.20.22.254` → `10.20.0.1 - 10.20.255.254`), gateway (`10.20.10.1` → `10.20.0.1`), and broadcast (`10.20.255.254` → `10.20.255.255`).
   - **Inside Servers (`10.11.11.32/27`):** Fixed broadcast (`10.11.11.62` → `10.11.11.63`).
5. **Credential Sanitization:** Removed plaintext personal/team passwords (`Vigh#1605`, `Mahesh0015`, `Prajyot0024`, `Vidy007`, `cisco`) and replaced `enable password` with `enable secret` placeholders.
6. **Interactive Prompts Removed:** Stripped `?` help prompts (`access-list 1 deny ?`, `route ?`) from config scripts.

---

## 2. Still To Do in Cisco Packet Tracer (Before Final GitHub Push)

- [ ] **Export crisp topology diagram:** Save a clear screenshot of the logical workspace to `assets/topology.png` and embed it in `README.md`.
- [ ] **Add verification screenshots:** Capture `show ip ospf neighbor`, `show standby brief`, `show etherchannel summary`, and successful `ping`/web/VoIP tests in `assets/`.
- [ ] **Document VoIP & WLC configs:** Your draft notes had empty `***** Wireless Network Configuration *****` and `***** VoIP Configuration *****` headers—export the Cisco Voice Gateway running config (`show running-config`) and screenshot your WLC WLAN/RADIUS/SSID screens, plus add the `Vlan70` SVI/HSRP config if VoIP uses SVI routing on the Core Switches.
- [ ] **Verify Core Switch unused ports:** The draft CLI notes had `int range fa0/3-5` (L2 Catalyst 2960 interface naming) under Catalyst 3850 Core Switches—double-check actual `show running-config` from `CORE-SW1` and `CORE-SW2` inside `Secure_Company_Network.pkt`.
- [ ] **Verify ASA `FWL1` vs `FWL2` public IP links:** Confirm in the `.pkt` file whether `FWL1 OUTSIDE2` (`197.200.100.2/30`) and `FWL2 OUTSIDE2` (`197.200.100.6/30`) match the Safaricom router interfaces (`197.200.100.0/30` and `.4/30`).

---

## 3. Report Cleanup (If Submitting/Attaching PDF)

If you also upload the academic PDF report (`docs/report.pdf`), consider fixing these inconsistencies first:
- **Page 1 vs Page 2:** Cover says `2024-25`, Certificate says `2020-21`.
- **Page 3:** Spelling of `ACKNOWLEGEMENT` → `ACKNOWLEDGEMENT` and `Dr. Vidya Chire` → `Dr. Vidya Chitre`.
- **Page 4:** Table of Contents lists `2.1 Block diagram` on Page 9, while the Network Diagram is on Page 8.
- **Page 5–7:** Template leftovers (`University's ICT setup`, `SEACOM & Safaricom` vs `Airtel ISP Router`, `VoIP: For LAN`, and contradicting paragraphs placing `DHCP/DNS` in Inside vs DMZ).
