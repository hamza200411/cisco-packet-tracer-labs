# Switching Fundamentals

VLANs, access ports and trunks. These are the labs I go back to when a trunk is not passing what I expect.

5 labs in this folder.

## Labs

### VLAN Basics

[vlan-basics.pkt](<vlan-basics.pkt>) &middot; *1 switch, 7 PCs*

Seven PCs on a single 2960, though only Fa0/1 and Fa0/2 are moved into VLAN 10. There is no trunk and no routing here, so the whole point was to check that the two hosts in VLAN 10 still reach each other while the other four PCs stay in VLAN 1. Short and simple, but it was the first time VLANs stopped being just a definition.

### Two VLANs Across Three Switches

[two-vlans.pkt](<two-vlans.pkt>) &middot; *3 switches, 6 PCs*

VLAN 10 and VLAN 20 are spread across two access switches, with a third switch in the middle. The middle switch has trunks on Fa0/1 and Fa0/2, but the other ends do not match: Switch0's trunk command sits on Fa0/4 while the cable is in Fa0/1, and Switch1 has no trunk configured at all. So the VLANs are there, but the saved file is really an example of a trunk that only looks right at one end.

### Four VLANs, Two Switches

[four-vlans-two-switches.pkt](<four-vlans-two-switches.pkt>) &middot; *1 router, 2 switches, 10 PCs*

Four VLANs (10, 20, 30 and 40) across two 2960s, with access ports spread over the four VLANs. The two switches are not linked to each other; each one connects to the 2911, and the router is left unconfigured with its interfaces shut down. The trunk commands on Switch0 are on ports that are not connected, so the VLANs stay local to each switch. I remember rechecking the port map more than once because the PCs are named by IP rather than by function.

### College Department VLAN Exam

[college-vlan-exam.pkt](<college-vlan-exam.pkt>) &middot; *4 switches, 10 PCs*

An exam-style lab with four switches named College, Net Dept., Comp Dept. and Math Dept. VLANs 10 to 40 are spread across the departments, and the College switch trunks to the other three. Two of those trunks use restricted allowed-VLAN lists (10,20,40 toward Math and 10,30,40 toward Comp); the Net Dept trunk is left open. The tricky part was keeping the VLANs consistent on both ends of each trunk.

### First Switch Configuration

[first-switch-config.pkt](<first-switch-config.pkt>) &middot; *1 switch, 2 PCs*

The first switch lab I kept: a 2960 renamed NETDEPT, VLAN 99 given the management address 192.168.0.2, encrypted passwords and an MOTD banner. Nothing fancy, but it covers the basic housekeeping I still do on every new switch.
