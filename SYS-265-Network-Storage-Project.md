# Summary
## Setting up machines initially
* Remember to add each machine to DNS
### Setting up Firewall 
* Set one interface to the LAN network
* Set one interface to the WAN network
* Set the LAN address to 10.0.5.2/24
* Set the WAN address to 10.0.17.2/24
* Ping 8.8.8.8 to test connection
### Setting up AD-DS
* Set the IP address to 10.0.5.5/24
* Set the default gateway to 10.0.5.2
* Add the AD Domain Services role 
* Add the DNS server role
* Add the DHCP server role
* Change the hostname and restart the computer
* Install Putty
#### Setting up User Accounts
* Create a Domain Admin account
* Make sure to add the Domain Admin account to the Domain Admins group
* Create a Domain User account
#### Setting up DNS forwarding
* If DNS is not forwarding, you need to set it up manually
* Right click on the DNS server in DNS manager and select properties
* Select forwarders
* Add the address of your default gateway
* Move that address to the top of the stack
#### Setting up DHCP
* Set up a DHCP zone 
* 10.0.5.100 - 254
* Set up the correct DHCP options 
### Setting up Workstation
* Make sure to change the name and join the domain 
## Setting up Network Managed Storage
### Network Architecture Overview
![Architecture Image](https://github.com/SirSertile/SYS-255-Lab-Journal/blob/master/moose/documentation/DavidSerateNetworkStorage.jpg?raw=true)
* You need 3 centos boxes 
  - mmaster 
  - mlog
  - mchunk
* Add a user with sudo privileges to each of them
* Run [this script](https://github.com/SirSertile/SYS-255-Lab-Journal/blob/master/moose/autojoin.sh) to autojoin to the domain
  - Make sure to specify a domain admin user with the -u flag
  - Make sure to specify a domain with the -d flag