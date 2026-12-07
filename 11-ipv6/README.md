# IPv6

IPv6 interface addressing, EUI-64, SLAAC and DHCPv6.

2 labs in this folder.

## Labs

### IPv6 Addressing

[ipv6-addressing.pkt](<ipv6-addressing.pkt>) &middot; *3 routers, 3 PCs*

Three 1941s, each with a PC on its Gi0/0 interface, all using 2000::/64. Two routers use 2000::1/64 and the third uses 2000::/64 eui-64. It is a small lab for interface addressing and EUI-64, not for routing protocols.

### SLAAC and DHCPv6

[ipv6-slaac-and-dhcpv6.pkt](<ipv6-slaac-and-dhcpv6.pkt>) &middot; *2 routers, 2 switches, 2 PCs*

Two 1841s, each with its own LAN. The first uses SLAAC with ipv6 nd other-config-flag; the second uses DHCPv6 with managed-config-flag, a pool for 2002::/64 and DNS 4444::4444. Putting them side by side made the difference between the two methods much clearer.
