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
* `yum install net-snmp-utils net-snmp`
### Configuring snmp
* Copy the `/etc/snmp/snmpd.conf` into a backup file
* `sudo systemctl enable snmpd & sudo systemctl restart snmpd `
* Check the status of the snmpd service and debug any errors
* `firewall-cmd --add-service=snmp --permanent`
* `firewall-cmd --reload`

