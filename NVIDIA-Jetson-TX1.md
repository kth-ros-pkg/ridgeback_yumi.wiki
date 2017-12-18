## NVIDIA Jetson TX1 Development kit

### Software installed

* XUbuntu 16.04.1
* Credentials
  * username: nvidia
  * password: nvidia
  * Other factory-default user:password pairs: ubuntu:ubuntu
* ROS Kinetic Kame Desktop Full
* Partitions: Multiple, set automatically by JetPack 3.1 installer.
* Network settings:
  * WiFi: connects to eduroam. DHCP enabled.
  * Ethernet: static IP 192.168.125.7. Goes into the TP-LINK router.
* Utilities: 
  * baobab
  * gparted
  * htop
  * openssh-server 
  * trash-cli
* Libraries: OpenCV 3.1

### Install utilities

```
sudo apt-get install baobab \
                     gparted \
                     htop \
                     openssh-server \
                     python-pip \
                     trash-cli
```


