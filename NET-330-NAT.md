# Summary 
## Setting up Static NAT
### Setting NAT interfaces
* To set up Static NAT, select an interface using the ```interface (interface name)``` command
* Use the command ```ip nat inside``` to specify it as the inside interface
* Use the command ```ip nat outside``` to specify it as the outside interface
### Setting Static NAT
* Create a static rule
  - ```ip nat inside source static (internal address) (external address)```
  - Any traffic from the external address will be forwarded to the internal address, and the internal address will be concealed]
## Setting up Port Address Translation
* Make sure to properly define your inside and outside interfaces
### Setting up PAT
* Run this command to determine the size of your IP pool
  - ```ip nat pool (pool name) (start IP) (end IP) netmask (netmask)```
  - Because you are doing PAT, the pool size will be 1, so the start IP and end IP will be the same
* Define an access list
  - ```access-list (access-list number) permit (ip address) (inverse subnet mask)```
  - An inverse subnet mask is the same as inverting all the bits of a normal subnet mask
    * 0.0.0.255 is the inverse of 255.255.255.0
    * 0.0.255.255 is the inverse of 255.255.0.0
* Assign pool and access rule 
   - ```ip nat inside source list (access-list number) pool (pool name) overload```
# Using Simulation Mode
* Simulation mode displays each packet in the righthand window and allows you to trace their path through the network
  - Useful for seeing routing in action
  - You can select packets and see their layer to layer details, which is useful for NAT 
* If it is going too slowly, use the skip button
* Filter packets so you only see the relevant ones
  - Filter for ICMP if you are looking at pings
  - Filter for BOOTP if you are looking for DHCP
