# Cisco Packet Tracer Labs

A collection of 60 Packet Tracer labs I built while studying in the Networks Department at the College of Computer Science and Mathematics, University of Mosul, between 2022 and 2026. Most of them started as class assignments, homework or exam practice. A few are experiments I kept because they were useful later.

The files are grouped by topic rather than by date. Each folder has its own README with a short note on every lab: what was configured, which addresses and VLANs were used, and what the lab was meant to practice. Original filenames have been cleaned up for GitHub.

## Background

I studied networks at the University of Mosul, in the College of Computer Science and Mathematics. The early labs are basic switch and router configuration, then the course moves through VLANs, routing, DHCP, ACLs and security, and the last few files are larger multi-site builds. Everything here was done in Cisco Packet Tracer, mostly between 2022 and 2026.

## Repository map

| Folder | Labs | What is inside |
| --- | ---: | --- |
| [Switching Fundamentals](<./01-switching-fundamentals/README.md>) | 5 | VLANs, access ports and trunks. These are the labs I go back to when a trunk is not passing what I expect. |
| [Inter-VLAN Routing](<./02-inter-vlan-routing/README.md>) | 6 | Getting traffic between VLANs, first with separate router interfaces and then with 802.1Q subinterfaces. |
| [Layer 3 Switching](<./03-layer-3-switching/README.md>) | 4 | Moving the inter-VLAN gateways onto 3560 switches, using SVIs, routed ports and static routes. |
| [Static Routing](<./04-static-routing/README.md>) | 7 | Manually built routing tables: default routes, floating statics, summaries and a larger multi-router lab. |
| [Dynamic Routing](<./05-dynamic-routing/README.md>) | 3 | RIP, an OSPF starting point and one very large RIP network. |
| [DHCP and Network Services](<./06-dhcp-and-services/README.md>) | 8 | DHCP from a server, DHCP from a router, relay with ip helper-address, and a DNS/web homework lab. |
| [Access Control Lists](<./07-access-control-lists/README.md>) | 8 | Standard and extended ACLs, including exam-style labs with very specific permit and deny requirements. |
| [Switch Security](<./08-switch-security/README.md>) | 5 | Port security, sticky MAC addresses, violation modes and DHCP snooping. |
| [Device Management](<./09-device-management/README.md>) | 4 | SSH, Telnet and SNMP, plus one management topology that was never configured. |
| [EtherChannel](<./10-etherchannel/README.md>) | 6 | Link bundling with LACP, PAgP and static on mode. |
| [IPv6](<./11-ipv6/README.md>) | 2 | IPv6 interface addressing, EUI-64, SLAAC and DHCPv6. |
| [Capstone Projects](<./12-capstone-projects/README.md>) | 2 | The larger builds: a three-switch L3 design and the final multi-protocol project. |
| **Total** | **60** | |

## How to use this

- Open the `.pkt` files with Cisco Packet Tracer 8.x. The final project was saved in 7.2, so it may ask to be converted on first open.
- The lab files contain the actual device configurations. There are no separate answer keys; use `show running-config` on the devices if you want to see how something was built.
- A few files are deliberately unfinished starting points. They are marked as scaffolds in their descriptions, so they are easy to tell apart from the completed labs.
- Some topics have more than one version of the same lab. That is intentional: I kept the earlier attempt, the homework version and the final version instead of deleting the history.

## What is covered

VLANs and trunks, router-on-a-stick, legacy inter-VLAN routing, Layer 3 switching with SVIs and routed ports, static routing (default, floating and summarized), RIP, OSPF and EIGRP, redistribution, NAT, DHCP (router, server and relay), standard and extended ACLs, port security, DHCP snooping, SSH, Telnet, SNMP, EtherChannel with LACP and PAgP, IPv6 addressing, SLAAC and DHCPv6, and a few larger multi-site builds.

## A note on the files

The files came from a folder of classwork, homework and practice saves. They are organized by topic here. Files were renamed to lowercase and hyphens so the links work cleanly on GitHub.

No two files are byte-for-byte identical. Some are close variants (the DHCP/DNS/web homework and the EtherChannel mode labs), but each one has a different saved configuration or topology.

## License

These are personal study files. They are shared under the MIT License; see [LICENSE](LICENSE).
