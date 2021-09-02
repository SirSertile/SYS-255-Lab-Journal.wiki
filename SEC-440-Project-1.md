# Table of Contents
* [[Project 1 Reflection]]
* [[Project 1 Testing]]
* [[Project 1 Configuration]]
# Project 1 Journal
# DAY 1
## Basic setup/networking of boxes
* Assigned WAN/LAN interfaces and networked them as per [[SEC-440 System Inventory]]
* Networked web01 as per [[SEC-440 System Inventory]]
   * Install httpd and allow port 80 through the firewall
## Setting up SSH on web01
* Set PermitRootLogin to no

### Adding MFA
* Install the ```epel-release``` yum package
* Install the ```google-authenticator``` yum package
* Run ```google-authenticator``` and set it up with your authenticator app
* Add the following line to /etc/pam.d/sshd

```
auth required pam_google_authenticator.so
```
* Change the following line in /etc/ssh/sshd_config from no to yes

```
ChallengeResponseAuthentication yes
```

## Setting a Default Route
* Create a default route for all packets to the default gateway of 10.0.17.2

```
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
```
## Setting up DNS
```
set system name-server 10.0.17.2
set service dns forwarding listen-address 10.0.5.1
set service dns forwarding allow-from 10.0.5.0/24
set service dns forwarding system
```
## Setting up Port Forwarding 
* Port forward 80/tcp to 10.0.5.100:80
```
set nat destination rule 10 description "Port Forwarding HTTP from WAN to web01"
set nat destination rule 10 destination port 80
set nat destination rule 10 inbound-interface (WAN interface)
set nat destination rule 10 protocol tcp
set nat destination rule 10 translation address (web01 ip)
set nat destination rule 10 translation port 80
```
* Port forward 22/tcp to 10.0.5.100:22
```
set nat destination rule 11 description "Port Forwarding SSH from WAN to web01"
set nat destination rule 11 destination port 80
set nat destination rule 11 inbound-interface (WAN interface)
set nat destination rule 11 protocol tcp
set nat destination rule 11 translation address (web01 ip)
```
## Setting up NAT masquerading
* This allows our hosts inside the LAN to access the WAN 
```
set nat source rule 10 description “NAT from LAN to WAN”
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 10.0.5.0/24
set nat source rule 10 translation address masquerade
```

## Setting up HA / VRRP
* VRRP stands for Virtual Router Redundancy Protocol
* [VYoS wiki reference](https://docs.vyos.io/en/latest/configuration/highavailability/index.html)
### Creating and assigning a virtual router group
```
set high-availability vrrp group (group name) vrid (ID #)
set high-availability vrrp group (group name) interface (interface name)
set high-availability vrrp group (group name) virtual-address (virtual address)
set high-availability vrrp group (group name) priority (priority level)
```
* Create a separate WAN and LAN group and assign the appropriate virtual addresses and interfaces to them 
* vrids must be the same across routers (i.e LAN = 1 on router 1, and LAN = 1 on router 2)