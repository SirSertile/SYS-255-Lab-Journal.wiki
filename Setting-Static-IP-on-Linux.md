##### Setting up Static IP
* Network settings located at /etc/sysconfig/network-scripts
* Network settings for each interface are in the file ifcfg-interfacename. Change them as seen below
     ```BOOTPROTO=none
     ONBOOT=yes
     IPADDR= (selected IP address)
     PREFIX=24
     GATEWAY= (gateway IP)
     DNS1= (DNS IP)
     DOMAIN= (Domain)```
* Restart the network with the command ```systemctl restart network```
* Set the hostname with ```hostnamectl set-hostname yourhostnamehere```
##### Alternate method
* Use the command ```nmtui```
* Select Edit a connection
* Select the correct interface and select edit
* Apply needed changes
* Set the hostname
* Restart the network with the command ```systemctl restart network```