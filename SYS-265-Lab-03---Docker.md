# Summary
## Setup
* On first install of Ubuntu, make sure to run ``sudo apt-get update``
* Install ranger ( file manager )
## Networking using netplan
* The config files for the network are located in /etc/netplan. 
* Edit the files to contain these lines.

``` dhcp4: no
addresses: [comma separated IP addresses, with CIDR in slash notation]
gateway4: GATEWAY_IP
nameservers:
    addresses: [comma separated IP addresses]
```