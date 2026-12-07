# Device Management

SSH, Telnet and SNMP, plus one management topology that was never configured.

4 labs in this folder.

## Labs

### SSH on Switches and a Router

[ssh-on-switches-and-router.pkt](<ssh-on-switches-and-router.pkt>) &middot; *1 router, 2 switches, 5 PCs*

SSH on a router and two switches. Each device has a hostname, domain name, local user and transport input ssh, and the switches have management SVIs at 192.168.10.99 and 192.168.20.99. This is the lab that replaced Telnet for me.

### Telnet Access

[telnet-access.pkt](<telnet-access.pkt>) &middot; *1 router, 2 switches, 2 PCs*

An older management lab: a router with a local user called hamza, and two switches, one with management IP 10.0.0.20 and an enable secret. The VTY lines are left on plain login rather than SSH, so it is useful mainly as a before-and-after comparison with the SSH lab.

### SNMP Monitoring

[snmp-monitoring.pkt](<snmp-monitoring.pkt>) &middot; *1 router, 1 switch, 2 PCs, 1 server*

A switch and a router configured with SNMP communities: public read-only and private read-write. The NMS server is at 192.168.10.10. It is a basic first look at SNMP, not a full monitoring setup.

### Network Management Scaffold

[network-management-scaffold.pkt](<network-management-scaffold.pkt>) &middot; *1 router, 2 switches, 5 PCs, 1 server*

A router with 192.168.10.0/24 and 192.168.11.0/24, two switches, several PCs and a server. No SSH, SNMP or syslog is configured in the saved file, so it is the blank topology for a management lab. I kept it separate from the finished SNMP and SSH labs.
