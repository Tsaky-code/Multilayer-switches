# Multilayer-switches

<img width="651" height="369" alt="Multild" src="https://github.com/user-attachments/assets/6d3fc243-deec-4db4-bea8-8a94f89afb3e" />
<img width="501" height="337" alt="multila" src="https://github.com/user-attachments/assets/1d5febfe-ea35-411e-8c5d-e385f7948a27" />
<img width="331" height="525" alt="Multil2" src="https://github.com/user-attachments/assets/96d50de8-060c-46b0-a034-81064b5523ba" /><img width="589" height="331" alt="multiq1" src="https://github.com/user-attachments/assets/e9e1a321-0964-4f60-bd1a-c061797ee03e" />
<img width="638" height="554" alt="multilw" src="https://github.com/user-attachments/assets/3439556b-03c2-4c17-b836-43e9629fd0c1" />
<img width="394" height="534" alt="multilq" src="https://github.com/user-attachments/assets/ca713ef6-4ab1-4801-ad2d-2a2b2f83f3ba" />
<img width="651" height="369" alt="Multild" src="https://github.com/user-attachments/assets/7d1bc037-9e59-45b0-9c2a-c8795b21401c" />

<img width="492" height="376" alt="multiintrfac" src="https://github.com/user-attachments/assets/6071354d-7089-4308-964f-84b82340e028" />
<img width="634" height="473" alt="Multi2" src="https://github.com/user-attachments/assets/dcb5c9d6-01bd-4d6e-9377-eb8cf6a1ce80" />
<img width="433" height="200" alt="multi1" src="https://github.com/user-attachments/assets/36572836-cded-4e8c-85d3-776beea8649a" />
<img width="602" height="557" alt="multi" src="https://github.com/user-attachments/assets/fb0b0353-d746-48c5-8411-7890a29858db" />


Cisco Layer 3 Multilayer Switch Infrastructure

Project Overview
This repository features the configuration of a Cisco Multilayer (Layer 3) Switch. It serves as the backbone of a campus network by handling high-speed Inter-VLAN routing, link aggregation, IP addressing, and upstream core routing.
Core Engineering Implementations

1. Inter-VLAN Routing & SVIs
Enabled IP routing on the core switch to route traffic between different departments. Configured Switched Virtual Interfaces (SVIs) to act as default gateways for local networks:
VLAN 10 (Data): `172.16.10.1/24`
VLAN 20 (Data): `172.16.20.1/24`
VLAN 22 (Voice): `172.16.22.1/24`
2. Link Aggregation (LACP EtherChannel) & Trunking
 Bundled physical interfaces `GigabitEthernet1/0/1` and `GigabitEthernet1/0/2` into a single logical trunk link (`Port-channel1`) using LACP (`mode active`). This provides high bandwidth and link redundancy.
Configured IEEE 802.1Q trunk links to allow multiple VLANs (10, 20, 22, 30, 40, 100) to cross network switches.
3. Local DHCP Server Deployment
Configured the switch to automatically assign IP addresses to end-user devices. 
 Created distinct DHCP scopes (`VLAN30`, `VLAN40`, `VLAN100`).
 Defined excluded IP address ranges (`.1` through `.10`) to safeguard static infrastructure assets like servers and printers.

4. Enterprise Routing & OSPF Engine
Turned the multilayer switch into a router to forward traffic outside the local network:
Dynamic Routing: Implemented OSPF process 1 (`router ospf 1`) inside Backbone Area 0 for the `172.16.0.0/16` network.
Static Routing: Set a Gateway of Last Resort pointing all external traffic (`0.0.0.0/0`) to the next-hop firewall gateway at `192.168.1.1`.

Hardware & Protocols Used
Device: Cisco Catalyst Layer 3 Switch (IOS 16.3.2)
Protocols: OSPF, LACP (802.3ad), Trunking (802.1Q), DHCP, PVST+ Spanning Tree


