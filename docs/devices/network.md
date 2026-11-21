# Network Hardware

The physical network: my own router and two managed switches, sitting behind the ISP router, that carry five VLANs between the house, the hypervisor, and the sensor.

## Why it's in the lab

Segmentation is the foundation of the lab. Personal devices, guests, the simulated business, the attack lab, and management each get their own VLAN, so a compromised lab machine can't reach my home network. Managed switches make that possible on a small number of cables, and the core switch's port mirror is how the IDS sees traffic crossing the network.

## At a glace
| Device | Role | Management |
|--------|------|------------|
| GL-iNet Flint 2 | Upstream router, Wi-Fi, gateway, and DHCP for VLAN 10 | 192.178.10.1 |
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

Trunk ports accept tagged frames only, and every other port carries a single VLAN untagged. VLAN 50 (management) exists only on the switch and OPNsense; it isn't on the Flint uplink or on Wi-Fi, so management is wired-only by design.




