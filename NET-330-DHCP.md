# Summary
## How to create pools
* To create a DHCP pool, open the DHCP server and enable the DHCP server in the services tab. 
* Select the DHCP service
## Working with serverPool
* Fill in the appropriate information for the IP pool you are looking for. 
* Remember to fill in Default Gateway, Start IP, and subnet mask. 
* The start IP is usually set to 20, 50, or 100.
* Select Add to add a new server pool. 
* To modify a pool, select it, edit the info, and hit save. 
## Assigning ip helper addresses
* Enter a vlan using the ```interface vlan (vlan number)```
* Enter the command ```ip helper-address (IP of DHCP server)```
## Any issues you encountered
* If you are using vlan 1, you need to go to each switch and select vlan 1 
* Run the command ```no shutdown``` to keep it running.