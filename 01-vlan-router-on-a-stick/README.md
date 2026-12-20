# VLAN Segmentation and Inter-VLAN Routing Using Router-on-a-Stick

**Platform:** Cisco Packet Tracer  
**Devices:** Cisco Catalyst 2960 Switch, Cisco ISR Router, Desktop PCs, and Laptop

## Project Overview

Designed and configured a departmental network infrastructure using VLAN segmentation and Router-on-a-Stick inter-VLAN routing.

The network consists of three logical departments: Admin (VLAN 10), Accounting (VLAN 20), and Engineering (VLAN 30).

Implemented Layer 2 VLAN segmentation by assigning switch access ports to their respective VLANs and configuring an IEEE 802.1Q trunk link between the switch and router.

Configured router subinterfaces with 802.1Q encapsulation to enable communication between VLAN 10 and VLAN 20 through a single physical router interface.

VLAN 30 was intentionally excluded from the router's trunk and inter-VLAN routing configuration to demonstrate departmental network isolation.

## Technical Implementation

- VLAN creation and departmental segmentation.
- Switchport access mode configuration.
- Interface range configuration for multiple switch ports.
- IEEE 802.1Q trunk configuration.
- Router-on-a-Stick implementation.
- Router subinterface configuration.
- Inter-VLAN routing and default gateway assignment.
- IP addressing and subnet configuration.
- Connectivity testing using ICMP ping and Packet Tracer PDUs.

## Expected Network Functionality

- Admin devices within VLAN 10 can communicate with each other.
- Admin devices can communicate with Accounting devices in VLAN 20 through the router.
- Engineering devices in VLAN 30 remain isolated from the configured inter-VLAN routing.

## Verification Commands

- `show vlan brief` – Verify VLAN creation and port assignments.
- `show interfaces status` – Verify switch port connectivity and VLAN membership.
- `show interfaces trunk` – Verify trunk operation and allowed VLANs.
- `show ip interface brief` – Verify router interface and subinterface status.
- `ping` – Test end-to-end network connectivity.

**Key Skills Demonstrated:** Cisco IOS CLI, VLAN Configuration, Layer 2 Switching, Trunking, 802.1Q Encapsulation, Inter-VLAN Routing, Router-on-a-Stick, and Network Troubleshooting.
