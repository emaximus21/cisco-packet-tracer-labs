# Cisco VoIP & IP Telephony Lab (Call Manager Express)

A Cisco Packet Tracer lab configuring **3 Cisco 7960 IP Phones** to register and place calls to each other using a **Cisco 2811 Router** as a Call Manager Express (CME) and DHCP server over a dedicated **Voice VLAN (VLAN 10)**.

![Network Topology](topology.png)

## How This Packet Tracer Lab Works
1. **Power & Physical Layer Bring-Up:** Each Cisco 7960 IP Phone starts unpowered in Packet Tracer. Dragging the AC Power Adapter into each phone's **Physical** tab supplies power so the phone boots and negotiates link up with `Switch1` (`Fa0/2`–`Fa0/4`).
2. **Voice VLAN & QoS Separation:** `Switch1` (Catalyst 2960) separates voice traffic into `VLAN 10` (`VOICE`) using `switchport voice vlan 10`, trusts Layer 2 CoS markings (`mls qos trust cos`), keeps the trunk uplink to `Router1` on `Fa0/1`, and enables `spanning-tree portfast` so phones come online without waiting through STP convergence.
3. **Router-on-a-Stick Subinterface:** `Router1` (Cisco 2811) terminates `VLAN 10` on subinterface `Fa0/0.10` (`192.168.10.1/24`) using 802.1Q encapsulation, acting as the default gateway for the voice subnet.
4. **DHCP + Option 150 (TFTP Discovery):** Each phone requests an IP address from `VOICE_POOL` (`192.168.10.0/24`). DHCP **Option 150** points the phones to `192.168.10.1` as their TFTP server so they can pull CME configuration/firmware metadata.
5. **CME Registration & Call Routing:** `Router1` runs `telephony-service` (SCCP signaling) with auto-registration and directory numbers (`ephone-dn`) `1001`, `1002`, and `1003`. Once registered, lifting a handset and dialing an extension sets up RTP voice media between phones on the same CME instance.

## Lab Objectives
- Create and assign a dedicated **Voice VLAN (`VLAN 10`)** on a Layer 2 switch.
- Configure **802.1Q trunking** and **Router-on-a-Stick** subinterface routing.
- Configure **DHCP with Option 150** to advertise the TFTP server IP to IP phones.
- Deploy **Cisco Call Manager Express (CME)** (`telephony-service`) with auto-registration and extensions `1001`–`1003`.
- Verify phone registration and end-to-end VoIP calling.

## Topology & Addressing

| Device | Model | Interface | IP / VLAN | Role |
| :--- | :--- | :--- | :--- | :--- |
| **Router1** | Cisco 2811 | `Fa0/0.10` | `192.168.10.1/24` | CME, TFTP & DHCP Server |
| **Switch1** | Catalyst 2960 | `Fa0/1` (Trunk) / `Fa0/2–4` (Voice) | `VLAN 10 (VOICE)` | Access Switch with QoS Trust |
| **IP Phone 1** | Cisco 7960 | Switch Port → `Fa0/2` | DHCP (`Ext. 1001`) | VoIP Endpoint |
| **IP Phone 2** | Cisco 7960 | Switch Port → `Fa0/3` | DHCP (`Ext. 1002`) | VoIP Endpoint |
| **IP Phone 3** | Cisco 7960 | Switch Port → `Fa0/4` | DHCP (`Ext. 1003`) | VoIP Endpoint |

## Key Configurations
* **Switch (`Switch1`):** Configured `vlan 10` (`VOICE`), trunk uplink on `Fa0/1`, and `switchport voice vlan 10` + `mls qos trust cos` + `spanning-tree portfast` on `Fa0/2–4`.
* **Router (`Router1`):** Configured `ip dhcp pool VOICE_POOL` with `option 150 ip 192.168.10.1`, subinterface `Fa0/0.10` with `encapsulation dot1Q 10`, and `telephony-service` supporting `max-ephones 3`, `max-dn 3`, and `ephone-dn` entries for `1001`, `1002`, and `1003`.

## Verification
1. Power on all IP Phones (drag the AC Power Adapter into each phone's Physical tab in Packet Tracer).
2. Run `show ephone` on `Router1` to confirm all 3 devices show **`REGISTERED`**.
3. Open **IP Phone 1 → GUI**, lift the handset, and dial `1002` or `1003` to confirm **`Connected`** status.

## Files Included
* `voip-cme-3-ip-phones.pkt` — Cisco Packet Tracer simulation file
* `topology.png` — Network topology diagram
