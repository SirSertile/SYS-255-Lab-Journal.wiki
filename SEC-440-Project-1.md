# DAY 1
## Basic setup/networking of boxes
* Assigned WAN/LAN interfaces and networked them as per [[SEC-440 System Inventory]]
* Networked web01 as per [[SEC-440 System Inventory]]
## Setting up Port Forwarding 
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