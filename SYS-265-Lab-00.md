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