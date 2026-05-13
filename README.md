# SOHO Network Design – Cisco Packet Tracer

## Project Overview
This project simulates a complete **Small Office / Home Office (SOHO) network** using Cisco Packet Tracer. It includes a router, switch, two wired PCs, a wireless laptop, and an access point with WPA2 security.

## Technologies & Protocols Used
- **Routing:** Static default route
- **Switching:** Basic VLAN‑free flat network
- **Wireless:** WPA2‑PSK, SSID `PTC_WiFi`
- **DHCP:** Automatic IP assignment for wireless client
- **IPv4 Addressing:** Private subnet `192.168.1.0/24`

## Device Configuration Summary
| Device | IP Address | Connected To |
|--------|------------|--------------|
| Router (1941) | `192.168.1.1` | Switch (Gig0/0), ISP (simulated) |
| Switch (2960) | management IP: none | Router, PCs, AP |
| PC0 | `192.168.1.10` | Switch |
| PC1 | `192.168.1.11` | Switch |
| Laptop (Wi‑Fi) | DHCP (e.g., `192.168.1.12`) | Access Point |
| Access Point | `192.168.1.2` | Switch |

## Testing & Verification
- `ping 192.168.1.1` from PC0 → successful (router reachable)
- `ping 192.168.1.11` from PC0 → successful (PC1 reachable)
- Laptop obtains IP via DHCP and can ping gateway

## How to Run This Project
1. Download and install **Cisco Packet Tracer** (free from NetAcad).
2. Download the `SOHO_Network.pkt` file from this repository.
3. Open the file in Packet Tracer.
4. Click **Simulation** mode or use **Realtime** mode to observe traffic.

## Files Included
- `SOHO_Network.pkt` – Packet Tracer project file

## Learning Outcomes
- Configuring router and switch interfaces
- Connecting wired and wireless clients
- Understanding IP addressing and default gateway
- Basic network troubleshooting with ping

## Author
Muhammad Wajhi Ul Hassan – HND in digital technologies
