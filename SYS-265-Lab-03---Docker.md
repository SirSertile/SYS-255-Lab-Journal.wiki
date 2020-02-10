# Summary
## Setup
* On first install of Ubuntu, make sure to run ``sudo apt-get update``
* Install ranger ( file manager )
## Networking using netplan
* The config files for the network are located in /etc/netplan. 
* Edit the file to contain these lines.

``` dhcp4: no
addresses: [comma separated IP addresses, with CIDR in slash notation]
gateway4: GATEWAY_IP
nameservers:
    addresses: [comma separated IP addresses]
```

* Once the file has been saved, run ``sudo netplan apply``
* You may have to run ``sudo netplan generate`` before this if its not working
## Setting hostname
* Run the command ``sudo hostname CHOSEN_NAME``
* Edit the file at /etc/hostname to reflect this change. 
* Edit the file at /etc/hosts to associate 127.0.0.1 with your chosen name. 
## Installing Docker
* Run the [Docker install script](https://github.com/SirSertile/SYS-255-Lab-Journal/blob/master/docker/dockerinstall.sh)
* Verify the install by checking if the docker service is running 