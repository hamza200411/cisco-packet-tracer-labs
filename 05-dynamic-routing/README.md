# Dynamic Routing

RIP, an OSPF starting point and one very large RIP network.

3 labs in this folder.

## Labs

### RIP Configuration

[rip-configuration.pkt](<rip-configuration.pkt>) &middot; *4 routers, 4 switches, 4 PCs*

Four routers running RIP across 10.0.0.0 through 70.0.0.0. The routers form a chain with a PC hanging off each one, and the saved config has no version 2 command, so it is still RIPv1. I used it to practice network statements and to see hop-count metrics change.

### OSPF Practice Topology

[ospf-practice-topology.pkt](<ospf-practice-topology.pkt>) &middot; *3 routers, 2 switches, 2 PCs*

A three-router OSPF practice topology with 10.0.0.0/8, 20.0.0.0/8 and 30.0.0.0/8 links and two LANs. The saved file has the IP addressing but no OSPF configuration, so it is really a starting point for the lab rather than a finished answer. I am keeping it as the blank version.

### Large RIP Network

[large-rip-network.pkt](<large-rip-network.pkt>) &middot; *5 routers, 17 switches, 22 PCs*

A 44-device RIP network with five routers and LANs on 144.186.x.x, 50.152.x.x and 210.98.x.x. It looks like a semester project draft: lots of devices are named CopySwitch1, CopyPC12 and so on, which is exactly how it was built. RIP is configured on all five routers.
