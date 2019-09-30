#### Summary
Used Vsphere to configure a Win10 and [[Opensense]] VMs. The firewall bridged two networks, 10.0.5.0/24(WAN) and 10.0.17.0/24(LAN). The Win10 machine was behind the firewall. All this was protected from the outer internet by another firewall. 
#### Configuring OpenSense
##### Setting up Network Adapters
* Set Network Adapter 1 to WAN
* Set Network Adapter 2 to LAN
##### Reassigning Interfaces 
This process changes which NICs are connected to the firewall as the LAN/WAN. 
To skip a step, hit enter on an empty field.
###### NOTE: The default username and password for opnsense is root/Ch@mpl@1n!19
* Hit 1 (Assign interfaces)
* Do not configure VLANs now
* WAN should be named em0
* LAN should be named em1
* Hit enter to skip the optional interface
##### Setting IPs for an interface
This has to be done for each interface (LAN/WAN)
* Hit 2 (Set interface IP Address)
* Do not use DHCP (we are setting IPs manually) 
###### LAN
* Enter IP address (10.0.5.2)
* Select 24 bits for the subnet (slash notation /8 /16 /24)
* No upstream gateway
* No DHCP
* No IPv6
* No LAN DHCP server
* No HTTP
###### WAN
* Enter IP address (10.0.17.131)
* Select 24 bits for the subnet (slash notation /8 /16 /24)
* Upstream gateway is 10.0.17.2
* IPv4 Nameserver is 10.0.17.2
* No DHCP
* No IPv6
* No LAN DHCP server
* No HTTP
#### Configuring Workstation (WKS01)
##### Setting IP 
* Network and sharing center 
* Right click on connection name
* Click on Properties 
* Click on Internet Protocol Version 4 (TCP/IPv4) 
* Select Use the following IP address
* Set an IPv4 address and subnet mask
###### IMPORTANT NOTE: The default gateway and preferred DNS server is the IP address of the LAN interface of your firewall.
###### IMPORTANT NOTE: The network interface on VMware of the workstation must be connected to the LAN network
#### Configuring Firewall from GUI 
Note: these steps must be done from the workstation inside the LAN
* Visit 10.0.5.2 in a web browser.
* Click on System Wizard
* Set Hostname to fw1-david
* Set Domain to david.local
* RFC1918 Networks: uncheck "Block private networks from entering via WAN"
* System root password - if changed, remember to write it down somewhere

# Make sure WKS01, AD01, DHCP01, and all other non-FW01 machines are connected to the LAN, not the WAN
#### Terms from Lab 
* WAN - Wide Area Network

Generally untrusted, on opposite side of the firewall
* LAN - Local Area Network

Generally trusted machines only - side that you manage. "Behind" the firewall. 
* Upstream Gateway 

If we view OpenSense firewalls like a filter, the upstream gateway is the input of un-filtered information. 
