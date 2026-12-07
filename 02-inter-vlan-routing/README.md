# Inter-VLAN Routing

Getting traffic between VLANs, first with separate router interfaces and then with 802.1Q subinterfaces.

6 labs in this folder.

## Labs

### Legacy Inter-VLAN Routing

[legacy-inter-vlan.pkt](<legacy-inter-vlan.pkt>) &middot; *1 router, 1 switch, 5 PCs*

Inter-VLAN routing the old way, with one physical router interface per VLAN. A 2901 has 192.168.100.1 and 192.168.200.1, and the five PCs are split between those two subnets. It is a good baseline before replacing the extra links with subinterfaces.

### Legacy Inter-VLAN Homework

[legacy-inter-vlan-homework.pkt](<legacy-inter-vlan-homework.pkt>) &middot; *1 router, 3 switches, 4 PCs*

The homework version of the legacy setup: three switches, one 2901 with two physical gateway links, and VLANs 10 and 20 using 172.10.10.1/16 and 172.20.10.1/16. Same idea as the first legacy lab, just with more switch ports and a cleaner address plan.

### Legacy Inter-VLAN Practice

[legacy-inter-vlan-practice.pkt](<legacy-inter-vlan-practice.pkt>) &middot; *1 router, 2 switches, 4 PCs*

Another pass at physical-interface inter-VLAN routing, this time with an ISR4331 and two 2960s. The router has 192.168.10.1 and 192.168.20.1, and the four PCs are split evenly. I used it to compare the cabling cost of this method with router-on-a-stick.

### Router-on-a-Stick

[router-on-a-stick.pkt](<router-on-a-stick.pkt>) &middot; *1 router, 1 switch, 6 PCs*

One 2960 trunked to an ISR4331, with subinterfaces for VLAN 10, VLAN 20 and the native VLAN 199. Six PCs, two per subnet, using 192.168.100.0/24, 192.168.150.0/24 and 192.168.200.0/24, all with the router as their default gateway. This is the version of inter-VLAN routing I ended up using most often.

### Router-on-a-Stick with SSH

[router-on-a-stick-ssh.pkt](<router-on-a-stick-ssh.pkt>) &middot; *1 router, 2 switches, 4 PCs*

Router-on-a-stick with two switches and a bit of management config added. The ISR4331 has subinterfaces for VLAN 10 and 20, SSH is enabled, and four PCs are spread across the two VLANs. Good reminder that the trunk and the subinterface tags have to match exactly.

### Inter-VLAN Homework

[inter-vlan-homework.pkt](<inter-vlan-homework.pkt>) &middot; *1 router, 3 switches, 4 PCs*

My submitted inter-VLAN homework: three 2960s, an ISR4331 with two physical gateway interfaces, and VLANs 10 and 20 on 192.168.10.0/24 and 192.168.20.0/24. Four PCs, two gateways, and a trunk between two of the switches. A lot of the work was checking that the trunk was actually carrying both VLANs.
