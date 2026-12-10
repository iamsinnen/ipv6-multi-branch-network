# IPv6 Multi-Branch Enterprise Network (Cisco Packet Tracer)

A multi-branch enterprise network designed and configured completely with **IPv6** in Cisco Packet Tracer, connecting **Headquarters (HQD)**, **Branch A1**, and **Branch 2B** through Layer 3 Multilayer Switches (Cisco 3560-24PS) and Edge Routers using static routing.

## Device Inventory

| Site            | Edge Router       | Multilayer Switch | Access Switch | End Devices          |
| :-------------- | :---------------- | :---------------- | :------------ | :------------------- |
| Headquarters    | `HQD EDGE ROUTER` | `HQD L3`          | `HQD SW`      | `HQD 1`, `HQD 2`, `HQD 3` |
| Branch A1       | `A1 EDGE ROUTER`  | `A1 L3`           | `A1 SW`       | `A1 1`, `A1 2`, `A1 3`    |
| Branch 2B       | `2B EDGE ROUTER`  | `2B L3`           | `2B SW`       | `2B 1`, `2B 2`, `2B 3`    |

## IPv6 Addressing Plan

| Segment                       | Subnet               | Device 1 (Interface / IP)       | Device 2 (Interface / IP)          |
| :---------------------------- | :------------------- | :------------------------------ | :--------------------------------- |
| HQ LAN                        | `FD12:DB8:1:1::/64`  | `HQD L3` (`Vlan1`: `::1`)       | `HQD 1`, `HQD 2`, `HQD 3`          |
| Branch A1 LAN                 | `FD12:DB8:1:2::/64`  | `A1 L3` (`Vlan1`: `::1`)        | `A1 1`, `A1 2`, `A1 3`             |
| Branch 2B LAN                 | `FD12:DB8:1:3::/64`  | `2B L3` (`Vlan1`: `::1`)        | `2B 1`, `2B 2`, `2B 3`             |
| HQ Switch–Router Link         | `FD12:DB8:10:1::/64` | `HQD L3` (`Vlan13`: `::1`)      | `HQD EDGE ROUTER` (`Gig0/0`: `::2`)|
| Branch A1 Switch–Router Link  | `FD12:DB8:11:1::/64` | `A1 L3` (`Vlan11`: `::1`)       | `A1 EDGE ROUTER` (`Gig0/0`: `::2`) |
| Branch 2B Switch–Router Link  | `FD12:DB8:12:1::/64` | `2B L3` (`Vlan12`: `::1`)       | `2B EDGE ROUTER` (`Gig0/0`: `::2`) |
| WAN: Branch A1 <-> Branch 2B  | `FD12:DB8:14:1::/64` | `A1 EDGE ROUTER` (`Se0/1/0`: `::1`) | `2B EDGE ROUTER` (`Se0/2/1`: `::2`) |
| WAN: Branch 2B <-> HQ         | `FD12:DB8:15:1::/64` | `2B EDGE ROUTER` (`Se0/2/0`: `::1`) | `HQD EDGE ROUTER` (`Se0/1/0`: `::2`) |
| WAN: Branch A1 <-> HQ         | `FD12:DB8:16:1::/64` | `A1 EDGE ROUTER` (`Se0/1/1`: `::1`) | `HQD EDGE ROUTER` (`Se0/1/1`: `::2`) |

## Key Configurations & Troubleshooting Highlights

- **IPv6 Routing Enabled:** Configured `sdm prefer dual-ipv4-and-ipv6 default` and `ipv6 unicast-routing` on all Cisco 3560 Multilayer Switches (`HQD L3`, `A1 L3`, `2B L3`) and Edge Routers.
- **SVI Workaround on 3560 Switches:** Resolved a Packet Tracer 3560 IPv6 Neighbor Discovery (NDP) issue on `no switchport` routed interfaces by assigning switch-to-router uplinks to dedicated VLAN SVIs (`Vlan11` on `A1 L3`, `Vlan12` on `2B L3`).
- **Routing Design:**
  - Configured IPv6 default routes (`::/0`) on `HQD L3`, `A1 L3`, and `2B L3` pointing to their respective Edge Routers.
  - Configured IPv6 static routes on `HQD EDGE ROUTER`, `A1 EDGE ROUTER`, and `2B EDGE ROUTER` for local and remote branch LANs across the full-mesh Serial WAN links.

## Repository Structure

| Path            | Description                                                      |
| :-------------- | :--------------------------------------------------------------- |
| `Topology/`     | Cisco Packet Tracer `.pkt` file and network topology diagram     |
| `Configs/`      | Running configurations (`show running-config`) for all devices   |
| `Screenshots/`  | End-to-end ping verification and `show ipv6 route` outputs       |
| `README.md`     | Project documentation                                            |

## Verification

- End-to-end IPv6 `ping` verified between all PCs across Headquarters (`HQD`), Branch A1 (`A1`), and Branch 2B (`2B`).
