# EtherChannel

Link bundling with LACP, PAgP and static on mode.

6 labs in this folder.

## Labs

### EtherChannel Basics

[etherchannel-basics.pkt](<etherchannel-basics.pkt>) &middot; *2 switches, 2 PCs*

Two 2960s with an LACP bundle between them, active on both sides, and two PCs. The simplest EtherChannel lab in the folder. It was mostly about checking that the port-channel came up before I added more links.

### EtherChannel Modes

[etherchannel-modes.pkt](<etherchannel-modes.pkt>) &middot; *4 switches*

Four 2960s with three channel groups mixing LACP active/passive and PAgP desirable/auto. No PCs, just switches, so the focus is entirely on which negotiation combinations form a bundle. I remember the active/passive pair being the one that clicked first.

### EtherChannel Mode Test

[etherchannel-mode-test.pkt](<etherchannel-mode-test.pkt>) &middot; *4 switches, 3 PCs*

Four switches and three PCs, with channel groups using on, active/passive and desirable/auto. The point was to test the mode combinations side by side and see which ones actually pass traffic.

### EtherChannel Mode Comparison

[etherchannel-mode-comparison.pkt](<etherchannel-mode-comparison.pkt>) &middot; *4 switches*

Another four-switch EtherChannel file, with channel groups 1 to 3 using active/passive, desirable/auto and on. It is close to the mode-test lab; I kept both because one has PCs and this one is switch-only.

### EtherChannel Practice

[etherchannel-practice.pkt](<etherchannel-practice.pkt>) &middot; *4 switches, 3 PCs*

Four switches, three bundles and three PCs. LACP, PAgP and static on are all in here.

### EtherChannel Lab Work

[etherchannel-labwork.pkt](<etherchannel-labwork.pkt>) &middot; *4 switches*

The EtherChannel lab work: four 2960s with LACP, PAgP and on bundles. Same material as the other EtherChannel labs, kept as a separate file.
