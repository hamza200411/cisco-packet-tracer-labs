# Capstone Projects

The larger builds: a three-switch L3 design and the final multi-protocol project.

2 labs in this folder.

## Labs

### Final Project: Multi-Protocol Network

[final-project-multi-protocol-network.pkt](<final-project-multi-protocol-network.pkt>) &middot; *24 routers, 18 switches, 41 PCs, 5 servers*

The big one: 88 network devices, 24 routers, 18 switches, servers, laptops and PCs. EIGRP AS 24, OSPF 100 and RIP all run in different parts of the network, with mutual redistribution, static NAT, ACLs and DHCP relay. It was saved in Packet Tracer 7.2 and is the closest thing here to a full semester project.

### Three L3 Switches with Static Routing

[three-l3-switches-static-routing.pkt](<three-l3-switches-static-routing.pkt>) &middot; *3 L3 switches, 9 switches, 12 PCs, 3 servers*

Three 3560s (M1, M2 and M3), nine access switches and web/DNS/DHCP servers. The L3 switches use routed ports and static routes for 150.20.10.0/24 through 220.20.10.0/24. It is a larger design built around Layer 3 switching rather than a router-on-a-stick.
