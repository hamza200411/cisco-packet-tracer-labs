# Access Control Lists

Standard and extended ACLs, including exam-style labs with very specific permit and deny requirements.

8 labs in this folder.

## Labs

### Standard ACL Basics

[standard-acl-basics.pkt](<standard-acl-basics.pkt>) &middot; *1 router, 2 switches, 4 PCs*

A 1941 with 192.168.1.0/24 and 192.168.2.0/24, RIP, and a named standard ACL called no-access that denies host 192.168.2.3. Four PCs, two switches. Simple enough to focus on the difference between standard and extended ACLs.

### ACL on the VTY Lines

[acl-on-vty-lines.pkt](<acl-on-vty-lines.pkt>) &middot; *2 routers, 2 switches, 5 PCs*

Two ISR4331s running RIP, with Telnet access controlled by a standard ACL named TELNET. It permits 192.168.1.2, denies 192.168.1.3, and uses login local with a local user. This was my first time applying an ACL to the VTY lines instead of a data interface.

### Standard ACL Test

[standard-acl-test.pkt](<standard-acl-test.pkt>) &middot; *2 routers, 2 switches, 4 PCs, 1 server*

A small test with two ISR4331s, two switches and access-list 10 permit host 192.168.10.2, applied outbound on Gi0/0/1. The rest of the 192.168.10.0/24 subnet is implicitly denied. I used it to check that I understood ACL direction and the implicit deny.

### Web Surfing ACL

[web-surfing-acl.pkt](<web-surfing-acl.pkt>) &middot; *2 routers, 1 switch, 1 PC, 2 servers*

Two 1941s connected over a serial link, with extended ACLs for web traffic. SURFING permits TCP 80 and 443 from the LAN, and BROWSING permits the established return traffic. The names describe the intent better than the numbers would.

### Full ACL Lab

[full-acl-lab.pkt](<full-acl-lab.pkt>) &middot; *4 routers, 3 switches, 7 PCs, 1 server*

Four 2811s, three switches, LANs on 192.168.10/20/30.0/24 and a server network on 20.0.0.0/8, all running RIP. There is a named standard ACL (deny-10), an extended ACL (PERHTTP) and a numbered ACL 10 blocking one host. It is a lot of ACL practice in one file.

### Full ACL Lab, Part 2

[full-acl-lab-part2.pkt](<full-acl-lab-part2.pkt>) &middot; *4 routers, 3 switches, 4 PCs, 2 servers*

The second full ACL lab: four routers, three switches, LANs on 192.168.10/11/20/30.0/24 and 209.165.x.x WAN links. ACL 110 blocks Telnet and FTP from 192.168.10.0/24, while ACL 111 limits 192.168.11.0/24 to specific web and FTP destinations. Good practice at writing rules in the right order.

### ACL Exam

[acl-exam.pkt](<acl-exam.pkt>) &middot; *2 routers, 2 switches, 5 PCs, 2 servers*

An ACL exam with two 1841s and two switches. The extended SURFING and BROWSING ACLs control web, ICMP and Telnet, and a standard telnet ACL restricts management access. The PC names spell out the requirements (permit telnet, deny telnet, block everything else), which makes the intent easy to follow.

### ACL Exam 2

[acl-exam-2.pkt](<acl-exam-2.pkt>) &middot; *2 routers, 2 switches, 3 PCs, 1 server*

The second ACL exam, with an 1841 and a 1941, 192.168.10.0/24 and 172.16.0.0/16. The rules cover HTTPS, HTTP, FTP, Telnet and ICMP, and each PC is named after what it is allowed to do. It is the most detailed ACL lab here.
