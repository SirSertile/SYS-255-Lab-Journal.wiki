#### Summary
#### Setting up FS01
##### Initial Configuration
* Set the VM to be on the LAN network 
##### Setting hostname
* Enter the `sconfig` command 
* Select option 2 (Computer Name)
* Set the hostname to FS01-david
* Set the domain to david.local
##### Setting Networking Config
* Enter the `sconfig` command 
* Select option 8 (Network Settings)
* Set the IP to 10.0.5.8
* Set the netmask to 255.255.255.0
* Set the gateway to 10.0.5.2 
* Set the DNS server to 10.0.5.6
* Restart to change the name of the server
##### Joining a domain
* Use `sconfig` again
* Select option 1 ( Domain/Workgroup ) 
* Connect to a domain and then restart
#### Setting up AD01 
##### Installing RSAT
* Select Add Roles and Features
* Make sure you are on the features tab
* Select File Server Resource Manager Tools
###### NOTE: the path to File Server Resource Manager Tools is Remote Server Administration Tools > Role Administration Tools > File Services Tools > File Server Resource Manager Tools 
##### Connecting to FS01 on AD01
* Right click on All Servers and select Add Servers
* Search for the name of the file server (FS01-David)
* Click on the name of the computer and then hit OK 
##### Creating OUs on AD01
* With Nesting 
* SYS255
  * Accounts
  * Computers
  * Groups
##### Populate the OU
* Create two users (Alice and Bob) in the Users OU 
* Create a Global Security group named Sales-Users in the Groups OU 
* Add Alice to the Sales-Users group 
##### Setting up File Services 
* Select the FS01-David server and right click and select Add Roles and Features
* Go to the Server Roles tab
* Select File Server and File Server Resource Manager 
###### NOTE: These are under File and Storage Services > File and iSCSI Services 
#### Set up the Firewall on FS01
##### Updating Firewall rules
* Enter this into the command line 
* `netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes`