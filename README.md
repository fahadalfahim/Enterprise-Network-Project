# End-to-End Enterprise Network Design and Configuration Using Cisco Packet Tracer

A complete multi-branch enterprise network designed, configured, and verified in **Cisco Packet Tracer 9.0** for **CSE 318: Computer Networks Laboratory**.

| Project Metadata | Details |
| :--- | :--- |
| **Course** | CSE 318: Computer Networks Laboratory |
| **Author** | Fahad Al Fahim (Student ID: `241131038`, Batch: `241`, B.Sc. in CSE) |
| **Submitted To** | Mostofa Kamal Sagor, Lecturer, Department of CSE |
| **Submission Date** | December 6, 2026 |
| **Simulator** | Cisco Packet Tracer 9.0 |
| **Base IP Block** | `172.16.0.0/16` (VLSM Subnetted) |

---

## Repository Structure

```text
Enterprise-Network-Project/
├── README.md                                  # Project overview, topology, IP plan, configs, and verification
├── LICENSE                                    # MIT License
├── .gitignore                                 # Ignore OS/editor temporary files
├── packet-tracer/
│   └── project-net.pkt                        # Cisco Packet Tracer 9.0 simulation file
├── configs/
│   ├── HQ-Router.ios                          # HQ-Router complete Cisco IOS configuration
│   ├── Branch1-Router.ios                     # Branch1-Router complete Cisco IOS configuration
│   └── Branch2-Router.ios                     # Branch2-Router complete Cisco IOS configuration
└── docs/
    ├── Enterprise_Network_Project_Report.docx # Full 8-chapter academic project report with all screenshots
    └── images/                                # Key topology, routing, service, and verification screenshots
```

---

## 1. Network Topology Overview

The enterprise topology models a three-site organization consisting of **Headquarters (HQ)**, **Branch 1**, and **Branch 2**, totaling **20 devices** across **6 VLSM subnets** (4 Ethernet LANs and 2 point-to-point serial WAN links):

![Complete Enterprise Network Topology](docs/images/fig-1.1-topology.png)

### Hardware & Physical Layout

| Device Type | Model / Module | Qty | Role & Assignment |
| :--- | :--- | :---: | :--- |
| **Routers** | Cisco 2911 ISR | 3 | `HQ-Router`, `Branch1-Router`, `Branch2-Router` |
| **WAN Modules** | `HWIC-2T` (Slot 3) | 3 | Adds `Serial0/3/0` and `Serial0/3/1` WAN interfaces |
| **Switches** | Cisco Catalyst 2960-24TT | 4 | Transparent Layer 2 switching for HQ LAN, Server Farm, Branch 1, and Branch 2 |
| **Servers** | Server-PT | 4 | Dedicated DNS (`172.16.1.18`), Web/HTTP (`172.16.1.19`), Email (`172.16.1.20`), and DHCP (`172.16.1.21`) |
| **Workstations** | PC-PT | 9 | 4 Static PCs at HQ (`HQ PC 1–4`), 3 DHCP PCs at Branch 1 (`B1 PC 1–3`), 2 Static PCs at Branch 2 (`B2 PC 1–2`) |

**Cabling Details:**
- **Copper Straight-Through:** Connects all PCs and servers to Catalyst 2960 `Fa0/1–Fa0/4` ports, and connects each switch `Gig0/1` uplink to its gateway router.
- **Serial DCE:** Connects `HQ-Router` (`Serial0/3/0` → `Branch1-Router Serial0/3/0`, `Serial0/3/1` → `Branch2-Router Serial0/3/0`). `HQ-Router` provides the `128000` bps DCE clock rate on both links.

---

## 2. IP Addressing & VLSM Subnetting

Starting from the private Class B block **`172.16.0.0/16`**, Variable Length Subnet Masking (VLSM) allocates address space in descending host-requirement order (`/28`, `/29`, `/30`) to prevent IP waste on point-to-point WAN links.

### VLSM Subnet Summary

| Subnet Name | Network | Prefix | Subnet Mask | Usable Host Range | Broadcast | Usable IPs |
| :--- | :--- | :---: | :--- | :--- | :--- | :---: |
| **HQ LAN** | `172.16.1.0` | `/28` | `255.255.255.240` | `172.16.1.1 – 172.16.1.14` | `172.16.1.15` | 14 |
| **Server Network** | `172.16.1.16` | `/28` | `255.255.255.240` | `172.16.1.17 – 172.16.1.30` | `172.16.1.31` | 14 |
| **Branch 1 LAN** | `172.16.1.32` | `/29` | `255.255.255.248` | `172.16.1.33 – 172.16.1.38` | `172.16.1.39` | 6 |
| **Branch 2 LAN** | `172.16.1.40` | `/29` | `255.255.255.248` | `172.16.1.41 – 172.16.1.46` | `172.16.1.47` | 6 |
| **WAN HQ–Branch1** | `172.16.1.48` | `/30` | `255.255.255.252` | `172.16.1.49 – 172.16.1.50` | `172.16.1.51` | 2 |
| **WAN HQ–Branch2** | `172.16.1.52` | `/30` | `255.255.255.252` | `172.16.1.53 – 172.16.1.54` | `172.16.1.55` | 2 |

### Complete Device Addressing Table

| Device | Interface | IP Address | Subnet Mask | Default Gateway | DNS Server |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **HQ-Router** | `Gig0/0` | `172.16.1.1` | `255.255.255.240` | N/A | N/A |
| **HQ-Router** | `Gig0/1` | `172.16.1.17` | `255.255.255.240` | N/A | N/A |
| **HQ-Router** | `Serial0/3/0` | `172.16.1.49` | `255.255.255.252` | N/A | N/A |
| **HQ-Router** | `Serial0/3/1` | `172.16.1.53` | `255.255.255.252` | N/A | N/A |
| **Branch1-Router** | `Gig0/0` | `172.16.1.33` | `255.255.255.248` | N/A | N/A |
| **Branch1-Router** | `Serial0/3/0` | `172.16.1.50` | `255.255.255.252` | N/A | N/A |
| **Branch2-Router** | `Gig0/0` | `172.16.1.41` | `255.255.255.248` | N/A | N/A |
| **Branch2-Router** | `Serial0/3/0` | `172.16.1.54` | `255.255.255.252` | N/A | N/A |
| **Switches (×4)** | Layer 2 | N/A (No Mgmt IP) | N/A | N/A | N/A |
| **HQ PC 1 – 4** | `Fa0` | `172.16.1.2 – 172.16.1.5` | `255.255.255.240` | `172.16.1.1` | `172.16.1.18` |
| **DNS Server** | `Fa0` | `172.16.1.18` | `255.255.255.240` | `172.16.1.17` | `172.16.1.18` |
| **Web Server** | `Fa0` | `172.16.1.19` | `255.255.255.240` | `172.16.1.17` | `172.16.1.18` |
| **Email Server** | `Fa0` | `172.16.1.20` | `255.255.255.240` | `172.16.1.17` | `172.16.1.18` |
| **DHCP Server** | `Fa0` | `172.16.1.21` | `255.255.255.240` | `172.16.1.17` | `172.16.1.18` |
| **B1 PC 1 – 3** | `Fa0` | **DHCP** (`172.16.1.34–38`) | `255.255.255.248` | `172.16.1.33` | `172.16.1.18` |
| **B2 PC 1 – 2** | `Fa0` | `172.16.1.42 – 172.16.1.43` | `255.255.255.248` | `172.16.1.41` | `172.16.1.18` |

---

## 3. Router & Routing Configuration

All three routers implement baseline management hardening (`enable secret`, encrypted console/VTY passwords, `service password-encryption`, MOTD banner, `logging synchronous`, and NVRAM persistence) alongside both **Static/Default Routing** and **Dynamic Routing (OSPFv2 Area 0)**.

- [configs/HQ-Router.ios](configs/HQ-Router.ios) — Router ID `1.1.1.1`, DCE clock rate `128000`, static routes to Branch 1 & 2, OSPF Area 0
- [configs/Branch1-Router.ios](configs/Branch1-Router.ios) — Router ID `2.2.2.2`, `ip helper-address 172.16.1.21` on `Gig0/0`, default static route, OSPF Area 0
- [configs/Branch2-Router.ios](configs/Branch2-Router.ios) — Router ID `3.3.3.3`, default static route, OSPF Area 0

| HQ-Router Routing Table | Branch1-Router Routing Table | OSPF Neighbor Adjacencies (`FULL`) |
| :---: | :---: | :---: |
| ![HQ Routing Table](docs/images/fig-5.2-hq-routing-table.png) | ![Branch 1 Routing Table](docs/images/fig-5.4-branch1-routing-table.png) | ![OSPF Neighbors](docs/images/fig-5.7-ospf-neighbors.png) |

---

## 4. Enterprise Network Services

### Email Service (SMTP & POP3)
- Hosted on **Email Server** (`172.16.1.20`) with domain `enterprise.com` and accounts `hq.admin`, `branch1.user`, and `branch2.user`.
- Verified two-way mail exchange across the WAN between `HQ PC 1` (`hq.admin@enterprise.com`) and `B1 PC 1` (`branch1.user@enterprise.com`).

### Centralized DHCP with WAN Relay
- Hosted on **DHCP Server** (`172.16.1.21`) using pool `serverPool` (Start IP `172.16.1.34`, Mask `255.255.255.248`, Gateway `172.16.1.33`, DNS `172.16.1.18`, Max Users `5`).
- Configured `ip helper-address 172.16.1.21` on `Branch1-Router` `GigabitEthernet0/0` to relay DHCP broadcasts across the WAN to the Server Farm.

### DNS & Web (HTTP) Services
- **DNS Server** (`172.16.1.18`) hosts A records for `www.enterprise.com` (`172.16.1.19`), `mail.enterprise.com` (`172.16.1.20`), `dns.enterprise.com` (`172.16.1.18`), and `dhcp.enterprise.com` (`172.16.1.21`).
- **Web Server** (`172.16.1.19`) serves a custom `index.html` accessible via `http://www.enterprise.com` from remote branch browsers.

| Email Two-Way Reply | DHCP Pool & Lease | DNS `nslookup` | Web Browser (`www.enterprise.com`) |
| :---: | :---: | :---: | :---: |
| ![Email Verification](docs/images/fig-6.8-email-verification.png) | ![DHCP Client](docs/images/fig-6.12-dhcp-client.png) | ![DNS nslookup](docs/images/fig-6.14-dns-nslookup.png) | ![HTTP Browser](docs/images/fig-6.16-http-browser.png) |

---

## 5. Testing, Simulation & Fault Recovery

End-to-end connectivity and resilience were verified using:
- **ICMP Ping & Traceroute:** Confirmed local and cross-branch reachability (e.g., `B2 PC 1` → `HQ PC 1` in 3 hops: `172.16.1.41` → `172.16.1.53` → `172.16.1.2`).
- **Simple PDU & Simulation Mode:** Verified hop-by-hop packet forwarding across switches, routers, and serial WAN links.
- **WAN Link Failure & Recovery:** Shutting down `HQ-Router Serial0/3/0` dropped OSPF adjacency and caused `100%` packet loss with `Destination host unreachable`; restoring with `no shutdown` automatically re-established OSPF `FULL` adjacency and `0%` packet loss.

| Traceroute Path | Simulation Mode | WAN Link Failure (`100%` Loss) | Link Recovery (`0%` Loss) |
| :---: | :---: | :---: | :---: |
| ![Traceroute](docs/images/fig-7.3-traceroute.png) | ![Simulation Mode](docs/images/fig-7.5-simulation-mode.png) | ![Link Failure](docs/images/fig-7.6-link-failure.png) | ![Link Recovery](docs/images/fig-7.7-link-recovery.png) |

---

## How to Open & Run

1. Clone this repository:
   ```bash
   git clone https://github.com/fahadalfahim/Enterprise-Network-Project.git
   ```
2. Open [packet-tracer/project-net.pkt](packet-tracer/project-net.pkt) in **Cisco Packet Tracer 9.0** (or newer).
3. Wait for link lights to turn green (or advance simulation time), then test `ping`, `tracert`, `nslookup`, DHCP lease renewal on Branch 1 PCs, Mail Browser on `HQ PC 1` / `B1 PC 1`, and Web Browser access to `http://www.enterprise.com`.
4. Read the full 8-chapter documentation with all 44 figures in [docs/Enterprise_Network_Project_Report.docx](docs/Enterprise_Network_Project_Report.docx).
