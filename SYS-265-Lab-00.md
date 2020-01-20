# Summary
## Setting up FW01
* Make sure you set one interface to the LAN adapter in vSphere
### Initial Configuration
* Set the LAN interface on FW01 to 10.0.5.2
* Do not set up DHCP on the LAN
* Do not revert to HTTP for web configurator
## Setting up WKS01
* Make sure you set the interface to the LAN network 
### Using webconfigurator to set up router
* default login is admin/pfsense
* Use https to visit 10.0.5.2
* hostname:fw01-yourfirstname
* domain:yourfirstname.local
* Primary DNS Server 8.8.8.8
* Uncheck block RFC1918 Private Networks (Step 4)
* If you change the password, take steps to remember it'
## Setting up AD01 
* Use `sconfig` to configure networking
* Set windows update to manual only 
### Installing AD on Server Core
* `cd` to `Windows/System32/en-US` and run `powershell.exe`
* Run the command `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`
## Joining Computer to Domain
* Run the command `add-computer –domainname "YourDomainName"  -restart`
* For some reason, setting the Default DNS to the AD01 server makes it work
## Setting up MGMT01
* Join the domain
* Install the following Features
  * AD DS and AD LDS Tools
  * DHCP Server Tools
  * DNS Server Tools
  * File Services Tools
* __NOTE: you must wait for it to all install for the features to be available__
* Right Click on All Servers and select Add Servers
* Select the server you want to add (AD01-david) and wait for it to add
* Right click on the server and select Manage As and login using a login for the AD01 server.
## Important
* If DNS is not forwarding, you need to set it up manually
* Right click on the DNS server in DNS manager and select properties
* Select forwarders
* Add the address of your default gateway 
* Move that address to the top of the stack
## Deliverable 7
* Looking for PTR records
  * I need to find PTR records on a separate machine 
  * [Get-DNSServerResourceRecord](https://docs.microsoft.com/en-us/powershell/module/dnsserver/get-dnsserverresourcerecord?view=win10-ps)
  * Specify -ZoneName as the name of the reverse lookup zone (`5.0.10.in-addr.arpa`)
  * Specify that it is on a remote computer using -ComputerName, otherwise it will look for the DNS record on the local machine. 
* [Test-NetConnection](https://docs.microsoft.com/en-us/powershell/module/nettcpip/test-netconnection?view=win10-ps)
  * Contains multiple tools for network connection testing 
  * SAK of network commands
  * Provides in-depth details
    - Ping (`Test-NetConnection -InformationLevel "Detailed"`)
    - TCP test (`Test-NetConnection -Port 80 -InformationLevel "Detailed"`)
    - Route Tracing (`Test-NetConnection -TraceRoute`)
* [Get-ADUser](https://docs.microsoft.com/en-us/powershell/module/addsadministration/get-aduser?view=win10-ps)
  * Used to find a specific user 
  * `-Filter` flag is required, but can be set to wildcard (*) to find everything
  * Uses Powershell Expression Language Syntax 

