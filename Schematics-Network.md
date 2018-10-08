# Network
The internet connection is handled by a dedicated router (can be cable or DSL etc.) and the only device that is connected to the router is the VMWare Server on eth0. 

Using a Vswitch, eth0 is connected to the PFsense Instance that is acting as router and firewall to seperate the WAN (outside world) from my LAN (inside world).

Using another vSwitch, I connect all VM instances to eth1 of the VMWare Server that is connected to my physical 8-port PoE switch that is connected to the other cabled items in my house. 

![OpenHouse Network Infrastructure Overview](https://raw.githubusercontent.com/openPhiL/openHouse/master/Wiki_images/openHouse_network_infrastructure_overview.png)