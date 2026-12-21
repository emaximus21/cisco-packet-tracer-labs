# Cisco Packet Tracer Lab: PAT (NAT Overload) Demo

A Cisco Packet Tracer lab demonstrating **Port Address Translation (PAT / NAT Overload)** on a Cisco 2911 router (`Router1`). Multiple private LAN hosts share a single public egress interface IP (`203.0.113.1`) with port/ICMP ID multiplexing to reach an external server (`8.8.8.8`), and the lab also documents the transition from a constrained Dynamic NAT pool (`100.0.0.1`–`100.0.0.2`) where pool exhaustion occurred.

## Lab Objectives
- Configure NAT inside (`Gi0/1`) and outside (`Gi0/0`) interfaces on `Router1`.
- Match internal LAN traffic with a standard ACL (`LAN_NAT_ACL`) and apply PAT (`overload`) using the egress interface IP.
- Configure a default static route toward the simulated ISP/Internet gateway (`203.0.113.2`).
- Compare Dynamic NAT pool exhaustion against PAT multiplexing and verify active translations.

## Topology & Addressing

| Device | Model | Interface | IP / Subnet | Role |
| :--- | :--- | :--- | :--- | :--- |
| **PC1–PC3** | End Hosts | NIC | `172.16.0.1–3/24` (GW `172.16.0.254`) | Internal LAN Clients |
| **Switch0** | Catalyst Switch | Access / Uplink | `172.16.0.0/24` | LAN Switching |
| **Router1** | Cisco 2911 | `Gi0/1` / `Gi0/0` | `172.16.0.254/24` / `203.0.113.1/30` | PAT / NAT Overload Router |
| **INTERNET** | Router | `Gi0/0` / `Gi0/1` | `203.0.113.2/30` / `8.8.8.1/24` | Transit / Upstream Gateway |
| **Server0** | Server | NIC | `8.8.8.8/24` (GW `8.8.8.1`) | External Target |

- **Prior Dynamic NAT Pool (replaced in demo):** `100.0.0.1`–`100.0.0.2`

## Key Configurations
* **Router (`Router1` — PAT Overload):** Configured `ip nat inside` on `Gi0/1`, `ip nat outside` on `Gi0/0`, standard ACL `LAN_NAT_ACL` permitting `172.16.0.0/24`, `ip nat inside source list LAN_NAT_ACL interface GigabitEthernet0/0 overload`, and default route `0.0.0.0 0.0.0.0 203.0.113.2`.
* **Dynamic-to-PAT Transition:** Cleared translations (`clear ip nat translation *`), removed the prior `DYNAMIC_POOL` mapping/pool, and applied interface overload.

## Verification
1. Trigger pings to `8.8.8.8` from `PC1`, `PC2`, and `PC3` so all three generate active sessions.
2. Run `show running-config | include nat` on `Router1` to confirm **`overload`** is active.
3. Run `show ip nat translations` and `show ip nat statistics` back-to-back to verify multiple inside local IPs sharing `203.0.113.1:<id>`.

## Files Included
* `<lab-file>.pkt` — Cisco Packet Tracer simulation file
* `topology.png` — Network topology diagram

> **Note:** Because Cisco IOS replaces the active inside-source statement when switching from Dynamic NAT to PAT, the final saved `.pkt` reflects PAT only. Pair it with earlier Dynamic NAT exhaustion screenshots or CLI logs if reviewers want both stages side by side.
