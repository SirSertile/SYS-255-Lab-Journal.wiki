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
* Change the hostname and restart the computer
* Install Putty
##### Setting up User Accounts
* Create a Domain Admin account
* Create a Domain User account
#### Setting up DNS forwarding
* If DNS is not forwarding, you need to set it up manually
* Right click on the DNS server in DNS manager and select properties
* Select forwarders
* Add the address of your default gateway
* Move that address to the top of the stack