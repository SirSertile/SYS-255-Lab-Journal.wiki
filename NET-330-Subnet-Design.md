# Summary
## Useful Cisco commands
* ```exec```
  - Begins a session with a router
  - Command line looks like ```(router name)>```
* ```enable```
  - Enters privileged exec mode 
  - Command line looks like ```(router name)#```
* ```configure``` or ```configure terminal```
  - Enters global configuration mode
  - Command line looks like ```(router name)(config)#```
* ```interface (type) (number)```
  - Enter interface configuration
  - Allows you to edit a specific interface's configuration
  - Command line looks like ```(router name)(config-if)#```
## Creating VLANs
* ```vlan (number)```
  - Creates a VLAN with the associated number
  - You can use the ```name (name)``` to name the newly created VLAN
## Assigning VLANs
* ```(config)interface range FastEthernet 0/(start)-(stop)``` 
  - This selects a range of interfaces to configure
  - Command line looks like ```(router name)(config-if-range)```
  - Once you have selected interfaces, use either of the next commands to assign it as a trunk or access port
* ```(config-if-range)switchport access vlan (vlan number)```
  - This changes the interface's vlan to access mode on a certain vlan
* ```(config-if-range)switchport mode trunk```
  - This changes the interface's vlan to trunk mode
## Configuring routing
* ```ip routing```
  - Enables routing on a multi layer switch
* ```interface vlan (vlan number)```
  - Configures a specific vlan
* ```ip address (IP of the router) (Netmask in dotted decimal)```
  - Sets the ip of the default gateway for the vlan being configured 
## Switchport 
* ```no switchport```
  - Converts a switch port to a router style port
* ```switchport```
  - Converts a router style port to a switch style port