# BADASS — Network Infrastructure Project

> Built a fully functional data center network simulation from scratch using 
> industry-standard technologies: Docker, BGP, VXLAN, and OSPF.

---

## What This Project Is

This project simulates how **modern data centers actually work internally** — 
the same networking stack used by AWS, Google Cloud, and Azure to connect 
thousands of servers together.

Built entirely from scratch inside a virtual machine, using real routing 
software and real network protocols — not simulations or abstractions.

---

## What I Built

### Part 1 — Network Infrastructure with Docker
Created two custom Docker images from scratch:

- A **host machine** image (Alpine Linux + networking tools)
- A **router image** running FRRouting — an open-source routing suite 
  used in production networks worldwide, with 4 routing daemons active:
  - `zebra` — core routing engine
  - `bgpd` — BGP protocol daemon
  - `ospfd` — OSPF protocol daemon  
  - `isisd` — IS-IS protocol daemon

Integrated both into GNS3 — a professional network emulator used by 
network engineers and Cisco-certified professionals.

### Part 2 — VXLAN Tunneling
Solved a real infrastructure problem: **how do you make servers on 
completely different physical networks behave as if they're on the same 
local network?**

The answer is VXLAN (Virtual Extensible LAN) — the same technology 
used by every major cloud provider to build virtual networks.

Built and configured:
- VXLAN tunnels between routers (VNI 10, UDP port 4789)
- Linux software bridges connecting tunnel interfaces to host ports
- **Static mode** — manual tunnel endpoint configuration
- **Dynamic multicast mode** — automatic tunnel discovery via group 239.1.1.1
- Verified with Wireshark packet capture showing VXLAN encapsulation

### Part 3 — BGP EVPN (Data Center Fabric)
Built a **mini data center network** using the same architecture 
used in production at hyperscale companies.

The challenge: in a real data center with thousands of servers, 
how do you automatically route traffic to the right server without 
manual configuration?

The solution: **BGP EVPN** (Ethernet VPN) — routers automatically 
advertise MAC addresses to each other through BGP, eliminating 
the need for manual configuration or traffic flooding.

Built and configured:
- **OSPF underlay** — automatic route discovery between all routers
- **BGP Route Reflector** — scales BGP sessions from O(n²) to O(n)
- **BGP EVPN** — automatic MAC address distribution across all VTEPs
- **VXLAN overlay** — Layer 2 connectivity across a Layer 3 network
- Verified automatic MAC learning without any IP address configuration

---

## Architecture

```
                    ┌─────────────────┐
                    │  Route Reflector │
                    │   (BGP RR)      │
                    │   OSPF + BGP    │
                    └────┬────┬────┬──┘
                         │    │    │
              ┌──────────┘    │    └──────────┐
              │               │               │
      ┌───────┴──────┐ ┌──────┴───────┐ ┌────┴─────────┐
      │   VTEP 1     │ │   VTEP 2     │ │   VTEP 3     │
      │ OSPF+BGP+    │ │ OSPF+BGP+    │ │ OSPF+BGP+    │
      │ VXLAN+Bridge │ │ VXLAN+Bridge │ │ VXLAN+Bridge │
      └──────┬───────┘ └──────┬───────┘ └──────┬───────┘
             │                │                │
          Host 1           Host 2           Host 3
       20.1.1.1/24       20.1.1.2/24      20.1.1.3/24
```

---

## Technologies & Protocols

| Technology | What it does in this project |
|------------|------------------------------|
| **Docker** | Containerized network nodes (hosts and routers) |
| **GNS3** | Professional network emulator |
| **FRRouting** | Open-source routing suite (used in production networks) |
| **OSPF** | Automatic route discovery between routers (underlay) |
| **BGP** | Inter-router route exchange, internet's routing protocol |
| **BGP EVPN** | Automatic MAC address distribution (overlay control plane) |
| **VXLAN** | Layer 2 tunneling over Layer 3 networks (overlay data plane) |
| **Linux bridge** | Software switching inside router containers |
| **Wireshark** | Network traffic analysis and verification |

---

## Skills Demonstrated

**Networking:**
- Deep understanding of Layer 2 vs Layer 3 networking
- Configured BGP with route reflection from scratch
- Configured OSPF for automatic route discovery
- Built VXLAN tunnels in both static and dynamic modes
- Understood and explained EVPN route types (Type 2 MAC/IP, Type 3 multicast)

**Linux:**
- Linux network interface management (`ip` command)
- Software bridge configuration
- VXLAN interface creation and management
- Container networking internals

**Infrastructure:**
- Docker image creation and optimization
- Network emulation with GNS3
- Packet analysis with Wireshark
- Understanding of modern data center architecture

---

## Project Structure

```
BADASS/
├── P1/                          # Docker + GNS3 setup
│   ├── host-akaddour/           # Host Docker image
│   │   └── Dockerfile
│   ├── routeur-akaddour/        # Router Docker image  
│   │   └── Dockerfile
│   └── P1.gns3project          # GNS3 project file
│
├── P2/                          # VXLAN tunneling
│   ├── static-mode/             # Manual VTEP configuration
│   │   ├── routeur_akaddour-1.sh
│   │   └── routeur_akaddour-2.sh
│   ├── Dynamic-Multicast-Mode/  # Automatic VTEP discovery
│   │   ├── routeur_akaddour-1.sh
│   │   └── routeur_akaddour-2.sh
│   └── P2.gns3project
│
└── P3/                          # BGP EVPN data center fabric
    ├── _akaddour-1.sh           # Route Reflector IP setup
    ├── _akaddour-1.conf         # Route Reflector FRR config
    ├── _akaddour-2.sh           # Leaf VTEP 1 IP + VXLAN setup
    ├── _akaddour-2.conf         # Leaf VTEP 1 FRR config
    ├── _akaddour-3.sh           # Leaf VTEP 2 IP + VXLAN setup
    ├── _akaddour-3.conf         # Leaf VTEP 2 FRR config
    ├── _akaddour-4.sh           # Leaf VTEP 3 IP + VXLAN setup
    ├── _akaddour-4.conf         # Leaf VTEP 3 FRR config
    └── P3.gns3project
```

---

## Author

**Amine Kaddouri**  
Student at 1337 (42 Network) — Morocco  
[GitHub](https://github.com/Aminekaddouri)