# Summary
## Setup
* Change the default index.html page on the web01 box. 
## Port forwarding on fw01
* Enter configure mode on fw01
* Create a NAT rule
```
set nat destination rule 10 description "Port Forwarding HTTP from WAN to web01"
set nat destination rule 10 destination port 80
set nat destination rule 10 inbound-interface eth0
set nat destination rule 10 protocol tcp
set nat destination rule 10 translation address 172.16.50.3
```
* Commit and save
* You should be able to access the webpage on the external IP of fw01
## Setting up PuTTY for tunnelling
* Create a session to the jump box for the class
* Save it under a descriptive name
* Go in the category window
* SSH > Tunnels
* Set the source port to 8080
* Check the box for Dynamic and Auto
* Select Add
* Go back to Session and select Save
## Setting up Chrome to use the tunnel
* Go to the network and sharing center
* Find the Internet Options window
* Select Connections
* Select LAN settings
* Select Advanced
* Clear all the boxes
* Set Socks to localhost port 8080
* You can now access stuff inside the network, but you will need to disable the tunnel to access the web normally. 
