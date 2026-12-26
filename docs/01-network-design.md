# 01 Network design

## Hardware

| Role | Device |
|---|---|
| Gateway / firewall | UniFi Cloud Gateway Max |
| Switch | UniFi Flex 2.5G 8 PoE |
| Hypervisor | Dell OptiPlex Micro (Intel 12th-gen i5, small form factor, quiet) |
| NAS | UGREEN 4-bay NAS (UGOS) |

## Addressing

One /24 per VLAN, using the pattern `10.0.<vlan>.0/24` (example scheme for this repo).

- The Servers DHCP pool starts at `.100`, leaving the addresses below it for static infrastructure. It first started at `.6`, which overlapped a static address.
- Infrastructure (hypervisor, NAS) uses static addresses outside the pool.
- The default/management network is kept separate and is renumbered last, because changing it can lock out the admin.

## Switch port plan

| Port | Role | Native VLAN | Tagged |
|---|---|---|---|
| 1 | Admin PC | Trusted (20) | none |
| 2 | Proxmox host (trunk) | Servers (30) | Media (35) |
| 3 | NAS | Servers (30) | none |
| 4 | Smart TV | TVs (45) | none (PoE off advised, not confirmed) |
| 5 | Printer (fixed address) | Printer (46) | blocked (PoE off) |
| 9 | Uplink to gateway | unchanged | unchanged |

The hypervisor port is a trunk so VMs can be placed on the Media VLAN by tag, while the host itself stays on Servers.

## Current limitation

Wi-Fi still comes from the ISP gateway, so wireless devices are neither segmented nor DNS-filtered. A UniFi access point (to be bought) is needed to put wireless devices on their VLANs. The IoT gadgets are Wi-Fi only and will join once it exists.

The ISP gateway is still routing, so the network sits behind a double NAT. Moving the ISP gateway to IP passthrough is deliberately the last step: it takes the internet down briefly and is done on site.
