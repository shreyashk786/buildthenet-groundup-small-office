# Small office from the ground up

_Level: intermediate — Enterprise Campus & LAN — VLANs · STP · DHCP · NAT · ACLs · SSH_

**Status: Verified.** Completed on 2026-12-18; every requirement was machine-checked against the network built in BuildTheNet and passed.

> This snapshot was taken after completion and has changed since: 2 requirements no longer pass as it stands now.

Snapshot taken 2026-12-18. Built in a simulation — no physical or production equipment was involved.

## Scenario

Open a one-floor studio for 6 designers and 2 reception staff. Start with two desks, a phone, guest Wi-Fi and an entry camera. Fit the services host and a single switched uplink in the comms room. The owner accepts one ISP circuit. Keep a spare switch and an offline configuration copy for recovery. Install 10 devices from an empty canvas. Earn 180 XP on verification.

### Why it matters

Prove the physical layout, switching, routing and security policy work together before handing over the site.

## Requirements

| # | Requirement | Status | Checked by |
|---|---|---|---|
| 1 | Read the design brief. Install the listed devices in their assigned rooms and racks. Open 3D to inspect the installation. | Not yet passing | Sandbox check |
| 2 | Join each pair of ports using the specified medium. Check both ends before connecting a link. Leave spare ports free. | Passed | Sandbox check |
| 3 | Create the VLANs, assign edge ports and configure uplinks. Inspect the VLAN and spanning-tree tables before routing traffic. | Passed | Sandbox check |
| 4 | Address the interfaces and install the routes below. Inspect show ip route on the routing devices and check the return path. | Passed | Sandbox check |
| 5 | Configure addressing and network services. Check each host’s subnet mask and gateway against the plan. | Passed | Sandbox check |
| 6 | Apply the access and management policies. Review the order of the rules and check the running configuration before handoff. | Passed | Sandbox check |
| 7 | Send the specified echo request. Follow the hops on the canvas and confirm that the reply reaches the source. Then verify the project. | Not yet passing | Sandbox check |

## Topology

![Topology diagram](topology.svg)

## Addressing

| Device | Interface | Address | Mask | Mode | Gateway |
|---|---|---|---|---|---|
| ISP | GigabitEthernet0/0/0 | 203.0.113.1/30 | 255.255.255.252 | routed |  |
| ISP | Loopback0 | 1.1.1.1/32 | 255.255.255.255 | routed |  |
| EDGE | GigabitEthernet0/0/0 | 10.0.250.2/30 | 255.255.255.252 | routed |  |
| EDGE | GigabitEthernet0/0/1.10 | 10.9.10.1/24 | 255.255.255.0 | routed |  |
| EDGE | GigabitEthernet0/0/1.20 | 10.9.20.1/24 | 255.255.255.0 | routed |  |
| EDGE | GigabitEthernet0/0/1.30 | 10.9.30.1/24 | 255.255.255.0 | routed |  |
| EDGE | GigabitEthernet0/0/1.40 | 10.9.40.1/24 | 255.255.255.0 | routed |  |
| EDGE | GigabitEthernet0/0/1.99 | 10.9.99.1/24 | 255.255.255.0 | routed |  |
| EDGE | GigabitEthernet0/0/1.50 | 10.9.50.1/24 | 255.255.255.0 | routed |  |
| FW | GigabitEthernet1/1 | 203.0.113.2/30 | 255.255.255.252 | routed |  |
| FW | GigabitEthernet1/2 | 10.0.250.1/30 | 255.255.255.252 | routed |  |
| SERVICES | Eth0 | 10.9.50.10/24 | 255.255.255.0 | VLAN 1 | 10.9.50.1 |
| ACC-1 | Vlan99 | 10.9.99.11/24 | 255.255.255.0 | routed |  |
| PC-1A | Eth0 | 10.9.10.22/24 | 255.255.255.0 | VLAN 1 | 10.9.10.1 |
| PC-1B | Eth0 | 10.9.10.23/24 | 255.255.255.0 | VLAN 1 | 10.9.10.1 |
| PHONE-1 | Eth0 | 10.9.20.21/24 | 255.255.255.0 | VLAN 1 | 10.9.20.1 |
| CAM-1 | Eth0 | 10.9.30.21/24 | 255.255.255.0 | VLAN 1 |  |
| AP-1 | GigabitEthernet0 | 10.9.40.21/24 | 255.255.255.0 | VLAN 1 |  |

## Device configurations

Running-configs as `show running-config` prints them in the BuildTheNet sandbox. Passwords, secrets, keys and SNMP communities are replaced with `<removed>`.

- [ISP](configs/ISP.txt)
- [EDGE](configs/EDGE.txt)
- [FW](configs/FW.txt)
- [ACC-1](configs/ACC-1.txt)

---

Built on [BuildTheNet](https://www.buildthenet.io/projects/proj-groundup-small-office)
