
The WiFi router is configured in the following way:

* **Firmware version**: 3.16.9 Build 150312 Rel.59597n
* **DHCP**: enabled.
  * Network Segment: 192.168.125.0
  * Subnet mask: 255.255.255.0
  * Start: 192.168.125.1
  * End: 192.168.125.199
  * Default gateway: 192.168.125.5
* **Reserved IP Addresses**
  * YuMi: 192.168.125.1
  * Ridgeback: 192.168.125.2
  * Optoforce left-hand sensor: 192.168.125.3
  * Optoforce right-hand sensor: 192.168.125.4
  * Router: 192.168.125.5 (address for accessing web utility for network setup)
  * Intel NUC (Ethernet): 192.168.125.6
* **WAN**: enabled. (this means you would have access to the internet if you connect a cable)
* **Port forwarding**
  * 11311 from 192.168.125.2
  * 22 from 192.168.125.2


Also, it is strongly recommended to add the following host names to the file ```/etc/hosts``` of the Clearpath Ridgeback, the Intel NUC, and the computer from which you'll remotely control ridgeback_yumi:

```
192.168.125.5		router-robots
192.168.125.50		ubuntuPC
192.168.125.1		yumi-robot
192.168.125.2		cpr-ridgeback
192.168.125.2		CPR-R100-0025
192.168.125.3		OPTODAQ-LEFT
192.168.125.4		OPTODAQ-RIGHT
192.168.125.6           intel-NUC
```

