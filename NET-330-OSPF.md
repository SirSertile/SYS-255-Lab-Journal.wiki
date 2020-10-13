# Summary
## Configuring router
* Run the command ```router ospf (pool number)```
  - This commands enters ospf editing mode, and turns on the ospf service
* For each network which is directly connected to the router, enter this command
  - ```network (Network ID) (wildcard address) area 0```
  - Area 0 indicates they are direct neighbors
  - The wildcard address is a bitwise inversion of the subnet mask.
## Configuring OSPF Authentication with MD5
* Select the interface you will configure
  - ```interface (interface name)```
* Set the ospf authentication password
  - ```ip ospf message-digest-key (key id) md5 (key word)```
* Exit
* Do this for each interface
## Configuring Authentication by area
* Enter the config-router mode for ospf
  - ```router ospf 1```
* Select the method of authentication. This relies upon if you picked MD5 or plaintext
  - ```area (area #) authentication message-digest``` for MD5 
  - ```area (area #) authentication``` for plaintext
