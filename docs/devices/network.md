# Network Hardware

The physical network: my own router and two managed switches, sitting behind the ISP router, that carry five VLANs between the house, the hypervisor, and the sensor.

## Why it's in the lab

Segmentation is the foundation of the lab. Personal devices, guests, the simulated business, the attack lab, and management each get their own VLAN, so a compromised lab machine can't reach my home network. Managed switches make that possible on a small number of cables, and the core switch's port mirror is how the IDS sees traffic crossing the network.

## At a glace
| Device | Role | Management |
|--------|------|------------|
| GL-iNet Flint 2 | Upstream router, Wi-Fi, gateway, and DHCP for VLAN 10 | 192.168.10.1 |
| TP-Link TL-SG2008 | Core mamaged siwtch, 8 ports, SPAN port for the sensor | 192.168.10.5 (VLAN 10) |
| Netgear GS308Ev4 | Downstream managed switch for extra ports | Out-of-band, from a dedicated port only |


## How it connects

ISP modem -> Flint 2 -> **TP-Link** (trunk: VLANs 10, 20, 30, 40) -> everything else. A second trunk runs from the TP-Link to the Netgear (VLANs 10 and 40).

**TP-Link port map**
| Port | Connected to | VLAN |
|------|--------------|------|
| 1 | Flint 2 uplink | Trunk 10, 20, 30, 40 |
| 2 | Proxmox built-in NIC | Trunk 10, 20, 30, 40, 50 | 
| 3 | Pi-hole | 10 |
| 4 | Netgear | Trunk 10, 40 |
| 5 | Admin laptop (wired) | 50 |
| 6 | Proxmox USB adapter (OPNsense WAN) | 10
| 7 | Security Onion monitor NIC | Mirror destinantion |
| 8 | Security Onion management adapter | 50 |


**Netgear port map**
| Port | Connected to | VLAN |
|------|--------------|------|
| 1 | Management access only (normally empty) | 1 |
| 4 | Proxmox USB adapter (attack lab bridge) `vmbr40` | 40 | 
| 8 | TP-link port 4 | Trunk 10, 40 |

Trunk ports accept tagged frames only, and every other port carries a single VLAN untagged. VLAN 50 (management) exists only on the switch and OPNsense; it isn't on the Flint uplink or on Wi-Fi, so management is wired-only by design.

## What it carries

<!-- Full VLAN table lives here in architetcure.md -->

Five VLANs. Subnets and gateways are in [Architecture](../architecture.md#natwork-segmentation).

- The Flint 2 is the gateway for VLAN 10 (Personal). OPNsense is the gateway for VLANs 20 through 50.
- The Flint 2 has a static route that sends 192.168.50.0/24 to OPNsense's VLAN 10 address (192.168.10.154). Without it, traffic for the management VLAN, including the GRE tunnel to the sensor, went out the internet uplink instead.
- DNS for VLAN 10 goes to the [Pi-hole](pihole.md).


## How it's monitored or protected

- **Port mirror:** the TP-Link copies traffic from every other port (1-6 and 8) to port 7, the Security Onion monitor NIC. Suricata and Zeek analyze everything that crosses the switch.
- **Ingress checking:** is on every TP-link port, so a port drops frames tagged for a VLAN it doesn't belong to. 
-**Config backups:** the TP-Link and Flint2 configs are exported and stored off the devices


## Design choices

- **Two switches instead of one bigger switch:** the TP-Link ran out of ports, so the Netgear was added downstream on a trunk. Only VLANs 10 and 40 cross that link.
- **Tagged-only trunks:** trunk ports drop untagged frames, so a device plugged into a trunk port doesn't land on any VLAN by default.
- **Mirror on the core switch:** almost all lab traffic crosses the TP-Link, so one mirror session covers most of the network. VM-to-VM traffic is covered separately, see [Proxmox](proxmox.md).
- **Save, then export:** TP-Link changes apply live but are lost on power loss unless saved to the startup config. After a power outage reverted ta trunk change, every change is now saved and exported.

## Known limitations

<!-- Design-level only. -->
- **VLAN 10 isn't behind OPNsense.** The Flint 2 routes the Personal VLAN, so OPNsense rules only filter the lab VLANs, not home traffic.
- **One mirror port, seven sources.** At peak, mirrored traffic can exceed what a single 1 Gbps port can carry, and the switch drops the excess before the sensor sees it. 




