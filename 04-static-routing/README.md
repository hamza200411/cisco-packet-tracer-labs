# Static Routing

Manually built routing tables: default routes, floating statics, summaries and a larger multi-router lab.

7 labs in this folder.

## Labs

### Routing Fundamentals

[routing-fundamentals.pkt](<routing-fundamentals.pkt>) &middot; *2 routers, 3 switches, 3 PCs*

Two 2911s connected by 10.10.10.0/30, with three LANs behind them: 192.168.10.0/24, 192.168.20.0/24 and 192.168.30.0/24. Static routes in both directions get the PCs talking. This was the lab where routing tables finally made sense.

### Static Routing, Three Routers

[static-routing-three-routers.pkt](<static-routing-three-routers.pkt>) &middot; *3 routers, 2 switches, 2 PCs*

A three-router chain I followed from a YouTube walkthrough. R1, R2 and R3 are linked by 10.10.10.0/30 and 11.11.11.0/30, with 192.168.10.0/24 and 192.168.20.0/24 on the ends. Straightforward static routing, mostly useful for practicing the order of the commands.

### Default Static Route

[default-static-route.pkt](<default-static-route.pkt>) &middot; *3 routers, 2 switches, 4 PCs, 1 server*

An edge-router lab with two LANs, an INTERNET router and a Google.com server at 15.5.5.5. Router0 and Router3 both use 0.0.0.0/0 upstream, with a specific static route for the far LAN. It shows how a default route keeps the branch routing table small.

### Floating Static Routes

[floating-static-routes.pkt](<floating-static-routes.pkt>) &middot; *3 routers, 2 switches, 2 PCs*

Three 2911s in a triangle with a primary path and a backup path. The floating static routes use AD 2, so the backup only appears when the main link goes down. That is the part worth watching in the routing table.

### Static Route Summarization

[static-route-summarization.pkt](<static-route-summarization.pkt>) &middot; *2 routers, 3 switches, 6 PCs*

R2 has 192.168.10.0/24 and 192.168.11.0/24, R1 has 192.168.13.0/24, and the two are joined by 10.10.10.0/30. R1 already has the 192.168.10.0/23 summary in place, which covers both 10.0 and 11.0 in one route; R2 has the route back to 13.0. Good practice for thinking in binary rather than one route per subnet.

### Large Static Routing Lab

[large-static-routing-lab.pkt](<large-static-routing-lab.pkt>) &middot; *6 routers, 4 switches, 3 PCs, 1 server*

Six routers, four switches, a server and several LANs, all tied together with static and default routes. There is a 192.168.0.0/21 summary in the middle, which is the part I spent the most time on. It is the biggest static-routing lab in the collection.

### Static Routing Homework

[static-routing-homework.pkt](<static-routing-homework.pkt>) &middot; *3 routers, 2 switches, 4 PCs*

Three ISR4331s in a line with 10.0.0.0/8, 20.0.0.0/8, 30.0.0.0/8 and 40.0.0.0/8, plus four PCs. The routes are simple, but the lab was a good check that I could build the whole path without looking at the answer.
