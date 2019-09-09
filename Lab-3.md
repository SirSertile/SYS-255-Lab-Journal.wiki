#### Summary
#### Setting up CentOS 
##### Setting up networking
* Network settings located at /etc/sysconfig/network-scripts
* Network settings for each interface are in the file ifcfg-interfacename. Change them as seen below
     ```BOOTPROTO=none
     ONBOOT=yes
     IPADDR=10.0.5.200
     PREFIX=24
     GATEWAY=10.0.5.2
     DNS1=10.0.5.5
     DOMAIN=david.local```
* Restart the network 
     ```systemctl restart network```