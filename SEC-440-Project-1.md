# DAY 1
* Assigned WAN/LAN interfaces and networked them as per [[SEC-440 System Inventory]]
* Networked web01 as per [[SEC-440 System Inventory]]
## Setting up HA / VRRP
* VRRP stands for Virtual Router Redundancy Protocol
* [VYoS wiki reference](https://docs.vyos.io/en/latest/configuration/highavailability/index.html)

```
set high-availability vrrp group (group name) vrid (ID #)
set high-availability vrrp group (group name) interface (interface name)
set high-availability vrrp group (group name) virtual-address (virtual address)
```

