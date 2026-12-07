# DHCP and Network Services

DHCP from a server, DHCP from a router, relay with ip helper-address, and a DNS/web homework lab.

8 labs in this folder.

## Labs

### DHCP Server Basics

[dhcp-server-basics.pkt](<dhcp-server-basics.pkt>) &middot; *1 switch, 9 PCs, 1 server*

A single 2960, nine PCs and a Server-PT acting as the DHCP server at 192.168.1.1. The server has two pools, and the one that handed out the leases leaves the gateway and DNS at 0.0.0.0, so the clients get addresses but no default gateway. It was my first look at DHCP without a router in the path.

### Router as DHCP Server

[router-as-dhcp-server.pkt](<router-as-dhcp-server.pkt>) &middot; *2 routers, 2 switches, 3 PCs, 3 servers*

A 2811 configured as a DHCP server for 192.168.1.0/24, with excluded addresses, DNS 172.16.0.100 and a second 2811 set to ip address dhcp. The second router is the client, which makes the lab test both ends of the exchange.

### DHCP Relay with ip helper-address

[dhcp-relay-ip-helper.pkt](<dhcp-relay-ip-helper.pkt>) &middot; *2 routers, 2 switches, 3 PCs, 3 servers*

The DHCP server sits on 172.16.0.0/16, but the clients are on 192.168.1.0/24. Router0 uses ip helper-address 172.16.0.200 to forward the broadcasts. Same topology as the previous lab, but now the server is centralised.

### Two DHCP Pools on One Router

[two-dhcp-pools.pkt](<two-dhcp-pools.pkt>) &middot; *1 router, 2 switches, 4 PCs*

An ISR4331 serving two LANs: 192.168.10.0/24 and 172.16.1.0/24. Both pools have exclusions, a default router, DNS 8.8.8.8 and the domain cisco.com. Two switches, two PCs, a laptop and a printer, so there are enough clients to see the leases.

### DHCP Server Homework

[dhcp-server-homework.pkt](<dhcp-server-homework.pkt>) &middot; *2 routers, 2 switches, 3 PCs, 3 servers*

Homework with two 2811s, two 2950 switches, and separate DHCP, DNS and web servers. Router0 runs a pool for 192.168.1.0/24 and also puts an ip helper-address on that same interface, pointing at the DHCP server on 172.16.0.0/16. It combines the server-based and relay-based parts in one file, and it is a good reminder to check which side the helper is on.

### DHCP, DNS and Web Homework

[dhcp-dns-web-homework.pkt](<dhcp-dns-web-homework.pkt>) &middot; *2 routers, 2 switches, 2 PCs, 3 servers*

Homework 3: two routers, two LANs and separate DHCP, DNS and web servers on 192.168.2.0/24. Router0 points its clients at the DHCP server with a helper address, and the DNS/web servers are reachable from the other side. This is the final version I kept.

### DHCP Lab Scaffold

[dhcp-lab-scaffold.pkt](<dhcp-lab-scaffold.pkt>) &middot; *2 routers, 2 switches, 3 PCs, 3 servers*

A DHCP lab scaffold with two ISR4331s, two switches, three servers and three PCs, but only three links and no configuration. All the router interfaces are still shut down. I kept it because it is a clean starting point for rebuilding the DHCP lab from scratch.

### DHCP, DNS and Web Homework (Earlier Draft)

[dhcp-dns-web-homework-draft.pkt](<dhcp-dns-web-homework-draft.pkt>) &middot; *2 routers, 2 switches, 2 PCs, 3 servers*

An earlier copy of the DHCP/DNS/web homework. The topology and addressing are the same as the final version; only a couple of lines on Router0 differ, so I kept it as the submitted draft rather than deleting it.
