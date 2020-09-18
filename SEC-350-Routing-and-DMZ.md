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
* Make sure the VM is on the DMZ network
* Create a new sudo user named david

```adduser david
passwd david
usermod -aG david```

* Set up the network with nmtui
  - Change the hostname to web01-david
  - Default gateway is your DMZ interface at 172.16.50.2
  - DMZ is a /29 address!
### Setting up NAT from DMZ to WAN on fw-01
* Enter configure mode
* Set up a rule that does NAT
```
set nat source rule 10 description “NAT FROM DMZ to WAN”
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade
```
* Commit, save, and exit
* Allows DMZ to talk to WAN
### Setting up DNS forwarding
* Enter these commands to set up DNS forwarding.
```
set service dns forwarding listen-address 172.16.50.2
set service dns forwarding allow-from 172.16.50.0/29
```
* Commit, save, and exit. 
### Setting up log-01
* Make sure it's on the DMZ network.
* Create a sudo user.
* Set up networking with nmtui.
  - Use the 172.16.50.5/29 address
  - Change the hostname to log01-david
  - Default gateway is your DMZ interface at 172.16.50.2
* Install, enable, and start httpd 
* Allow the http/https service through the firewall 
  - ```firewall-cmd --add-service=(service name) --permanent```
  - Remember to reload the firewall
  - ```firewall-cmd --reload``` 
### Testing httpd 
* Go onto rw-01 
* Edit the network connection's IPv4 settings
* Select "Routes..."
* Set the address to 172.16.50.0 (DMZ network)
* Set the netmask to 255.255.255.248 (/29)
* Set the gateway to the WAN address of your firewall.
### Setting up rsyslog 
* Go to log-01
* Using firewall-cmd, allow port 514 for UDP and TCP.
  - ```firewall-cmd --add-port=514\(UDP or TCP) --permanent```
* Reload the firewall.
* Edit the file at ```/etc/rsyslog.conf```
* Uncomment the lines under "Provides UDP syslog reception" and "Provides TCP syslog reception"
* Restart the rsyslog service
### Configuring rsyslog client on web-01
* Go to web-01
* Create the file ```/etc/rsyslog.d/sec350.conf```
   - The file should have one line
   - ```user.notice @172.16.50.5```
* Restart rsyslog
* Go to log-01 and check the ```/var/log/messages``` file.
* On web-01, run a test message through the logger.
   - ```logger -t test TESTFROMWEB01```