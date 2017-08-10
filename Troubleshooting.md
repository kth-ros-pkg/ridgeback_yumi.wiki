
## Ridgeback not connecting to WiFi after restarting the router

This is a common problem, related to the way in which ```conmanctl``` handles connections. If you start your router after Ridgeback has connected to your WiFi network, it will not be able to re-connect automatically.

In order to solve this, you can:

1. Restart Ridgeback by turning it OFF and then ON again. (If **YuMi** is powered ON, turn it OFF before shutting down Ridgeback)
2. Connect an Ethernet cable to Ridgeback switch, access it via SSH, and connect again to the WiFi network.The procedure is explained [here](https://github.com/YoshuaNava/ridgeback/wiki/Getting-started#how-to-connect-ridgeback-to-a-wifi-network)