# Summary
## Setting up BGP 
* Set this up in configure mode.
  - ```router bgp (router's AS number)```
  - The AS number identifies a network 
## Neighbor Identification
* Set this up in configure-router mode
  - ```neighbor (IP of peer) remote-as (AS number of neighbor)```
* This identifies the nearby networks
## Network Advertisement
* Set this up in configure-router mode
  - ```network (network address) mask (netmask as dotted decimal)```
* This tells neighboring networks which networks are behind the router.
### OSPF Network Advertisement
* Set this up in configure-router mode
  - ```redistribute ospf (ospf number)```