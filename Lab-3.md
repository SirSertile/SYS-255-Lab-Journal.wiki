#### Summary
#### Setting up CentOS on DHCP01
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
* Restart the network with the command ```systemctl restart network```
* Set the hostname to dhcp01-david with ```hostnamectl set-hostname yourhostnamehere```
##### Alternate method
* Use the command ```nmtui```
* Select Edit a connection
* Select the correct interface and select edit
* Apply needed changes
* Set the hostname to dhcp01-david
* Restart the network with the command ```systemctl restart network```
##### Adding a privileged user
* ```useradd``` username 
* ```passwd``` username
* ```usermod -aG ``` target_group username
###### Note: for a privileged user, target_group is ```wheel```. 
##### Remote Access
* ```ssh address``` allows you to access the machine at a certain address
##### Note: this works on AD01, not WKS01
