# Cisco Packet Tracer Lab: EtherChannel (LACP, PAgP & Layer 3)

A guided Cisco Packet Tracer lab demonstrating **EtherChannel** between two Catalyst 2960 access switches and two Catalyst 3650 distribution switches, using LACP, PAgP and a static Layer 3 channel. Static routes let the PCs reach the server across the Layer 3 link.

## Lab Objectives
- Configure a Layer 2 EtherChannel trunk between `ASW1` and `DSW1` using **LACP**.
- Configure a Layer 2 EtherChannel trunk between `ASW2` and `DSW2` using **PAgP**.
- Configure a **static Layer 3 EtherChannel** between `DSW1` and `DSW2`.
- Add static routes so `PC1` and `PC2` can reach `SRV1`.
- Identify the default load-balancing method (`src-mac`) and change it to `src-dst-ip`.

## Topology & Addressing

![Topology](topology.png)

| Device | Model | Interface | IP / Subnet | Role |
| :--- | :--- | :--- | :--- | :--- |
| **PC1, PC2** | End Hosts | NIC | `172.16.1.0/24` (GW `172.16.1.254`) | LAN Clients |
| **ASW1** | Catalyst 2960 | `Po1` (`G0/1-2`) | Layer 2 trunk | Access Switch |
| **DSW1** | Catalyst 3650 | `Vlan1` / `Po2` (`G1/0/1-2`) | `172.16.1.254/24` / `10.0.0.1/30` | Distribution Switch |
| **DSW2** | Catalyst 3650 | `Vlan1` / `Po2` (`G1/0/1-2`) | `172.16.2.254/24` / `10.0.0.2/30` | Distribution Switch |
| **ASW2** | Catalyst 2960 | `Po1` (`G0/1-2`) | Layer 2 trunk | Access Switch |
| **SRV1** | Server | NIC | `172.16.2.1/24` (GW `172.16.2.254`) | Target Server |

`Po1` on each distribution switch uses `G1/0/3-4`. End host and SVI addresses were pre-configured.

## Key Configurations

### ASW1
```
interface range g0/1 - 2
 channel-group 1 mode active
interface port-channel 1
 switchport mode trunk
port-channel load-balance src-dst-ip
```

### DSW1
```
interface range g1/0/3 - 4
 channel-group 1 mode active
interface port-channel 1
 switchport mode trunk
interface range g1/0/1 - 2
 no switchport
 channel-group 2 mode on
interface port-channel 2
 ip address 10.0.0.1 255.255.255.252
ip routing
ip route 172.16.2.0 255.255.255.0 10.0.0.2
port-channel load-balance src-dst-ip
```

### DSW2
```
interface range g1/0/3 - 4
 channel-group 1 mode desirable
interface port-channel 1
 switchport mode trunk
interface range g1/0/1 - 2
 no switchport
 channel-group 2 mode on
interface port-channel 2
 ip address 10.0.0.2 255.255.255.252
ip routing
ip route 172.16.1.0 255.255.255.0 10.0.0.1
port-channel load-balance src-dst-ip
```

### ASW2
```
interface range g0/1 - 2
 channel-group 1 mode desirable
interface port-channel 1
 switchport mode trunk
port-channel load-balance src-dst-ip
```

## Verification
1. Run `show etherchannel summary` to confirm `Po1(SU)`, `Po2(RU)` and bundled `(P)` ports.
2. Run `show ip route` on `DSW1` and `DSW2` to confirm the static routes.
3. Run `show etherchannel load-balance` to confirm `src-dst-ip`.
4. Ping `172.16.2.1` from `PC1` and `PC2`.

![EtherChannel summary](verify-etherchannel-summary.png)

![Static routes](verify-static-routes.png)

## Files Included
* `EtherChannel_LACP_PAgP_Layer3.pkt` — Cisco Packet Tracer simulation file
* `topology.png` — Network topology diagram
* `verify-*.png` — CLI verification screenshots
