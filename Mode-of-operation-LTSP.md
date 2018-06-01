The mode of operation depends upon whether we have an existing DHCP server in the network or not. If we have an existing DHCP then we don't want LTSP setup to provide DHCP services. Since it could create trouble in our network. LTSP offers 2 modes of operation -

   - Standalone
   - Non-Standalone



# Standalone
It means LTSP server also provides DHCP service to the clients. Its has dnsmasq installed and cofigured inside it. It also has a NAT configuration which by default configured inside the vagrant box. Thus, LTSP server acts as a gateway to the internet for the clients. User can specify standalone mode of operation by putting a `yes` in STANDALONE variable in `settings.sh` file

![standalone mode of operation](https://image.ibb.co/fa77Fy/standalone.png)

# Non-Standalone
It means LTSP server will not provide DHCP services to the clients. As there is an existing DHCP server present in the network. In this case LTSP server is not the gateway to the internet. In this case the network interface of LTSP server must have fixed IP also, it should belong to same network as range given by the DHCP server. DHCP server will then provide IP address to the client and then client can boot from the LTSP server. User can specify standalone mode of operation by putting a `no` in STANDALONE variable in `settings.sh` file.

_Example_ - lets say DHCP server is the network `192.168.12.0/24`. Then LTSP server should also be in the same network.
![non-standalone mode of operation](https://image.ibb.co/g0OqLy/nonstandalone.png)