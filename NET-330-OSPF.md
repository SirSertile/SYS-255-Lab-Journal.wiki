# Summary
## Configuring router
* Run the command ```router ospf (pool number)```
  - This commands enters ospf editing mode, and turns on the ospf service
* For each network which is directly connected to the router, enter this command
  - ```network (Network ID) (wildcard address) area 0```
  - Area 0 indicates they are direct neighbors
  - The wildcard address is a bitwise inversion of the subnet mask.