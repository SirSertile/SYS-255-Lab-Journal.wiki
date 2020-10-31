# Summary
Set up wks01
## Setting up wks01
* Make sure wks01 is on the LAN network
* Add a user named david-adm
* Elevate that user to an administrator
* Change the hostname to wks01
* Static config the IP
  - IP Address:  172.16.150.50
  - Netmask:  255.255.255.0
  - Gateway:  172.16.150.2
  - DNS:  172.16.150.2
## Creating a NAT rule and DNS forwarding
* SSH to your fw01 box or log in to your fw01 box directly
* Create a NAT rule to forward packets to the LAN
```
set nat source rule 15 description "NAT FROM WAN TO LAN"
set nat source rule 15 outbound-interface eth0
set nat source rule 15 source address 172.16.150.0/24
set nat source rule 15 translation address masquerade
```
* Set up DNS forwarding 
```
set service dns forwarding listen-address 172.16.200.2
set service dns forwarding allow-from 172.16.200.0/28
```
* Commit, save, and exit.
## Setting up fw-mgmt
* Make sure fw-mgmt has an interface attached to LAN, and one attached to MGMT 
* Assign the LAN address (eth0) to 172.16.150.3/24
* Assign the WAN address (eth1) to 172.16.200.2/28
* Helpful commands 
  - ```set interfaces ethernet (interface name) address (address in slash notation)```
  - ```set interfaces ethernet (interface name) description (description)```
  - ```delete interfaces ethernet (interface name) address dhcp```
    * Used to delete the interface if it is configured via dhcp
* Set the gateway next-hop and name server to fw01's LAN interface
  - ```set protocols static route 0.0.0.0/0 next-hop 172.16.150.2```
* Set the name server to fw01's LAN interface
  - ```set system name-server 172.16.150.2```
* Set the hostname.
  - ```set system host-name fw-mgmt```
* Commit, save, and exit
## Moving log01 to the MGMT network
### Configuring log01
* Change log01's network adapter to MGMT
* Using nmtui, change these settings
  - IP: 172.16.200.10
  - Gateway: 172.16.200.2
  - DNS: 172.16.200.2
* Remember to restart the network service
### Configuring web01 
* Edit the file /etc/rsyslog.d/sec350.conf
   - The file should have two lines, alter it to be
```
user.notice @172.16.200.10
authpriv.* @172.16.200.10
```
* Restart the rsyslog service
### Configuring fw01
* Enter configure mode
* Run this command
  - ```set system syslog host 172.16.200.10 facility authpriv level info```
  - ```set system syslog host 172.16.200.10 facility auth level info```
* Commit, save, and exit
## Enabling networking in MGMT
* Create NAT source rules
```
set nat source rule 10 description “NAT FROM MGMT TO LAN”
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 172.16.200.0/28
set nat source rule 10 translation address masquerade
```
* Set up DNS forwarding for the MGMT Network.
```
set service dns forwarding listen-address 172.16.200.2
set service dns forwarding allow-from 172.16.200.0/28
set system name-server 172.16.150.2 
```
## Set a static route from DMZ to MGMT 
* Enter configure mode on the fw01 box
* Run this command
  - ```set protocols static route 172.16.200.0/28 next-hop 172.16.150.3```
* Commit, save, and exit

## Enabling logging for fwmgmt
* Enter configure mode on fwmgmt
* Run these commands 
   - ```set system syslog host 172.16.200.10 facility authpriv level info```
   - ```set system syslog host 172.16.200.10 facility auth level info```


## Setting up MGMT01
* Make sure this is on the MGMT box
* mgmt01 is a Windows Server box 
* Set a static IP address
  - IP Address: 172.16.200.11
  - Netmask: 255.255.255.240
  - Gateway & DNS: 172.16.200.2
* Add a local Admin account