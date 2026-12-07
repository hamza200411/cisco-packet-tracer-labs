# Switch Security

Port security, sticky MAC addresses, violation modes and DHCP snooping.

5 labs in this folder.

## Labs

### Port Security Basics

[port-security-basics.pkt](<port-security-basics.pkt>) &middot; *1 switch, 5 PCs*

One 2960, five PCs and a hub. Port security is enabled on Fa0/1 and Fa0/2 with sticky MAC addresses, a maximum of two, one-minute aging and violation protect. The hub is there to show what happens when more than one device shows up on a port.

### Port Security Across Switches

[port-security-across-switches.pkt](<port-security-across-switches.pkt>) &middot; *3 switches, 4 PCs*

Three 2960s with a trunk between the first two, and port security configured on both access and trunk ports. Some ports use static MAC addresses, others use maximum counts. It was a check that port security does not stop at the access layer.

### Port Security with Sticky MACs

[port-security-sticky.pkt](<port-security-sticky.pkt>) &middot; *1 router, 4 switches, 6 PCs*

Four switches and a router, with sticky MAC addresses, a maximum of three and violation restrict on Fa0/2. I used it to compare restrict with the protect mode from the first port-security lab.

### Port Security and VLAN Security

[port-security-and-vlan-security.pkt](<port-security-and-vlan-security.pkt>) &middot; *1 router, 3 switches, 5 PCs*

Three switches and a router, with VLANs 10, 20 and 100. Most access ports use switchport nonegotiate and port security with violation restrict. VLAN 100 looks like a blackhole VLAN for unused ports, which is the part I wanted to remember.

### DHCP Snooping

[dhcp-snooping.pkt](<dhcp-snooping.pkt>) &middot; *2 switches, 3 PCs, 1 server*

Two 2960s and a DHCP server. Snooping is enabled globally, the port facing the DHCP server is trusted, and the access ports are rate-limited to six DHCP packets per second. A short lab, but it explains why the trust command matters.
