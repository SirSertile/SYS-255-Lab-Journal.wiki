# Summary
## Setting up DNS Server on mgmt01
* Select Add roles and features
* Hit Next until you get to the Server Roles menu
* Select DNS Server
* Finish the install 
## Creating Zones
* Open the DNS Manager 
* Right Click on your DNS Server
* Select configure DNS Server
* Select Create a forward lookup zone
* Select This server maintains the zone 
* Set the zone name to sec350.local
* Set the zone file to sec350.local.dns
* Do not allow dynamic updates
* Set the forwarder to fw01's LAN interface
## Creating DNS Entries
* Enter the sec350.local zone and create a new DNS entry
* Select an A level record 
* Input hostname and IP
## Create a Reverse Lookup Zone
* Select New Zone
* Select Primary 
* Select IPv4 Reverse Lookup Zone
* Set the Network ID to 172.16.200.
* Leave the settings at default and run through the wizard until the end. 
* Repeat this for the 172.16.150. network 
## Setting up fw01 
* We have to set up forwarding for fw01 so it will send packets to the dns server
* On fw01, input these
```
set service dns forwarding allow-from 172.16.50.0/29
set service dns forwarding allow-from 172.16.150.0/24
set service dns forwarding listen-address 172.16.50.2
set service dns forwarding listen-address 172.16.150.2
set service dns forwarding domain sec350.local server 172.16.200.11
```
* As long as ```show service dns``` shows the forwarding and listen addresses correctly, you just need to input ```set service dns forwarding domain sec350.local server 172.16.200.11```
## Setting up fw-mgmt
* We have to set up forwarding for fw01 so it will send packets to the dns server
* On fw-mgmt input these
```
set service dns forwarding allow-from 172.16.200.0/28
set service dns forwarding listen-address 172.16.200.2
set service dns forwarding domain sec350.local server 172.16.200.11
```
* As long as ```show service dns``` shows the forwarding and listen address correctly, you just need to input ```set service dns forwarding domain sec350.local server 172.16.200.11```