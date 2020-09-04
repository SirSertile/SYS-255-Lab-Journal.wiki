# Summary
Doing basic setup for a network
Working with VyOs
## Setting up VMs 
### rw-01 
* Make sure this is connected to the WAN.
* This is for outside testing of the network.

### fw-01
* Open up the VM settings.
* Select Add Device and add a new Network Card.
* Assign one to WAN, one to DMZ, and one to LAN.

## Configuring fw-01
* fw-01 runs on vyos, which is similar to cisco. 
### Editing VyOS configs
#### Configure-commit-save-exit
* VyOS needs to enter configure mode to change settings.
  - ```configure```
* These changes need to be committed, which applies them to the running config. 
  - ```commit```
* To have these changes persist, they need to be saved, which allows them to persist on reboots.
  - ```save```
* The exit command takes you out of configure mode. 
  - ```exit```
#### Changing the hostname
* Enter configure mode.
  - ```configure```
* Set the hostname.
  - ```set system host-name fw1-david```
* Commit the changes.
  - ```commit```
* Save the changes.
  - ```save```
* Exit configure mode.
  - ```exit```
#### Assign interfaces
* Enter configuration mode
  - ```configure```
* Check which interfaces are available 
  - ```show interfaces```
  - If you are in configure mode, it gives you more information, including the MAC address.
* If any are configured, delete them. (lo doesn't count - it's the loopback address)
  - ```delete interfaces ethernet (interface name) address dhcp```
* Assign an address for WAN, DMZ, and LAN.
  - ```set interfaces ethernet (interface name) address (address in slash notation)```
* Assign a description for WAN, DMZ, and LAN.
  -```set interfaces ethernet (interface name) description (description)```
* Commit, save, then exit. 
#### Set default gateway and name server
* Set static route for the default gateway
  - ```set protocols static route 0.0.0.0/0 next-hop (default gateway IP)```
* Set name server
  - ```set system name-server 10.0.17.2```
* Commit, save, and exit.
### Setting up web-01
* Create a new sudo user named david
```adduser david
passwd david
usermod -aG david```
