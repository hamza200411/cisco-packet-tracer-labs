# Layer 3 Switching

Moving the inter-VLAN gateways onto 3560 switches, using SVIs, routed ports and static routes.

4 labs in this folder.

## Labs

### Layer 3 Switch Routing

[layer3-switch.pkt](<layer3-switch.pkt>) &middot; *1 router, 1 L3 switch, 2 PCs*

A 3560 with ip routing enabled and SVIs for VLAN 10 and 20 (192.168.10.1 and 192.168.20.1). Two PCs sit in those VLANs, and the ISR4331 in the file is not configured. This was my first working L3 switch, and it made the extra router-on-a-stick link look unnecessary.

### L3 Switch and Router

[layer3-switch-and-router.pkt](<layer3-switch-and-router.pkt>) &middot; *1 router, 1 L3 switch, 2 switches, 4 PCs, 1 server*

Four VLANs on a 3560, two access switches and a routed uplink to an 1841. The switch handles 192.168.10.0/24 through 192.168.40.0/24 with SVIs, while 192.168.50.0/24 connects it to the router and a server on 200.10.10.0/24. A good mix of switching and routed ports.

### Router-on-a-Stick vs L3 Switch

[router-on-a-stick-vs-l3-switch.pkt](<router-on-a-stick-vs-l3-switch.pkt>) &middot; *1 router, 1 L3 switch, 2 switches, 4 PCs*

This file has two separate topologies in it. One is a router-on-a-stick setup with VLANs 10 and 20 on an ISR4331; the other is a 3560 doing the same job with SVIs. I kept them side by side to compare the config and the cable count.

### Static Routing Between L3 Switches

[static-routing-between-l3-switches.pkt](<static-routing-between-l3-switches.pkt>) &middot; *2 L3 switches, 2 PCs*

Two 3560s routing between 10.10.0.0/24 and 10.20.0.0/24 over a 192.168.1.0/24 transit VLAN. Each switch has a static route to the other's LAN, and SSH is configured on both. The port config is repetitive (almost every access port is VLAN 10 with PortFast and nonegotiate, except MS1 Fa0/1 in VLAN 20), which is exactly why I remember it.
