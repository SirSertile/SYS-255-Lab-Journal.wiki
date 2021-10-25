# Cleaning up old boxes
* Power down U1-U3, HA1-HA2, vyos2, and web02
# Making vyos1 non-redundant 
* On vyos1, change the IP of eth0 to 10.0.5.1 and change the IP of eth1 to 10.0.6.1
* Make sure that the DNS forwarding is listening to 10.0.5.1 and also to 10.0.6.1 so that OPT and LAN have DNS forwarding
```
set service dns forwarding listen-address 10.0.5.1
```
* Delete everything under high-availability
```
delete high-availability
```
# Setting up rocky1
* Attach rocky1 to the OPT network
* Use nmtui to add these details
  - IP: 10.0.6.100/24
  - Default Gateway: 10.0.6.1
  - DNS server: 10.0.6.1
* Test connection
* Install nginx with yum 
* Use systemctl to enable and start nginx 
* Use firewall-cmd to allow port 80
