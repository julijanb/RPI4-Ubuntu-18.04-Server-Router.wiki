Welcome to the RPI4-Ubuntu-18.04-Server-Router wiki!

This project is to set up an Ubuntu router. With Netpan, NetworkMangager, Dnsmasq and Ufw Firewall.

Netplan is used as a network management tool to configure eth0, eth1, wlan0 and br0. To configure eth0 all WAN either with a static IP address or with a dynamic IP address. A network address from the 192.168.x.x / 24 range is assigned to the LAN. However, network addresses are also possible in 10.0.0.0/8 and 172.16.0.0/16. When choosing the network address, you should make sure that you select a network area that is not in the WAN network address area. Because that can lead to confusion in communication.

In my example I use DHCP for the WAN but for the LAN 192.168.10.1/24.
The IP address is assigned to the br0. The br0 is a logical interface which is created eth1 and wlan0 are assigned to br0.


Because Natpan has no hotspot support. The NetworkManager has the additional tools to set up a WiFi hotspot.

That would be all for our network setup.