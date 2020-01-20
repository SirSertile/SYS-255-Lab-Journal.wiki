# Summary
## Setting up FW01 through WKS01
### Initial Configuration
* Select the SNMP menu under services
* Select Enable the SNMP Daemon
* Select LAN 
* Restart SNMP with the refresh icon in the upper right hand corner 
## Setting up NMON01
* Add a named sudo user
* Manually configure the IP, hostname, DNS server, and default gateway.
* Disable root ssh
### Config via SSH
* Install Putty on MGMT01
* SSH into nmon
* `yum install net-snmp-utils`
## Setting up snmp on web-01
* `yum install net-snmp-utils net-snmp`
### Configuring snmp on web01
* Copy the `/etc/snmp/snmpd.conf` into a backup file
* `sudo systemctl enable snmpd & sudo systemctl restart snmpd `
* Check the status of the snmpd service and debug any errors
* `firewall-cmd --add-service=snmp --permanent`
* `firewall-cmd --reload`
## Adding snmp to AD01
* Use the Add Roles and Features wizard
* SNMP is under the Features tab
## Adding snmp tools to mgmt01
* Use the Add Roles and Features wizard
* SNMP tools is under the Remote Admin Tools > Feature Administration Tools
## Configuring SNMP on web01
* `Set-NetFirewallRule -DisplayGroup "Remote Event Log Management" -Enabled True`
* Use the Computer Management tool after right clicking on AD01
* Go to Services 
* Select SNMP Service 
* Add an Accepted Community (SYS265)
* Add a host to accept SNMP packets from (nmon01-david)
* Restart the SNMP service
# Deliverable Hunting 
* What is SNMP
  - SNMP is Simple Network Management Protocol
  - SNMP has been in existence since 1988, and was initially used to monitor network devices like routers and switches
  - SNMP now is used to monitor network devices and also edit configurations on them. 
  - SNMP has two ways of identifying a stats from a device. 
    * OID: Object IDentifier. It comes in the form of numbers separated by periods. 
    * MIB: Management Information Base. This takes the form of characters separated by periods. Think of MIB like a name, whereas OID is an IP
  - There are two methods of getting data from SNMP, polling and traps. 
  - Polling is where a monitoring service asks for a specific OID/MIB, and receives a reply from the client.
  - Traps are where a specific client sends an update to the monitoring service. 
  - SNMP versions
    * SNMP version 2 is most commonly used, but is not encrypted. Secured by a community name.
    * SNMP version 3 is encrypted, and is secured by a username and password.
* Forwarding DNS
  - DNS needs to be forwarded through the DNS manager to function
  - This way, if a name is not in local DNS, the DNS server knows where to ask for it 
  - Think about Recursive DNS
  - Under the DNS section of Server Manager, select DNS Manager on your desired server
  - Right click on your the DNS server name and select Properties
  - Select the Forwarders tab and select Edit 
  - Add the desired DNS server, usually the Default Gateway
  - Select it and move it to the top with the Up and Down buttons. 
* `tcpdump`
  - `tcpdump` is a command-line packet analyzer 
  - Similar to wireshark
  - `-F` flag outputs the result of `tcpdump` to a specified file
  - `-AAA` flag outputs the packets as ASCII. Can read HTML pages and plaintext 
  - `-c` flag exits `tcpdump` after a specified number of packets

