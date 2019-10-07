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
##### Updating Firewall rules
* Enter this into the command line 
* `netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes`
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
##### Opening File Server Resource Manager 
* Select File and Storage Services
* Select Servers 
* Select FS01-David
* Right click and select File Server Resource Manager 
##### Creating a new share 
* Select File and Storage Services 
* Select Shares 
* Right click and select New Share
* Select SMB Share - Quick
* Select FS01-David in the Server box 
* Do not alter the Select By Volume box 
* Name the share Sales 
##### Setting Permissions
* Go to the Permissions screen
* Select customize permissions
* Select the Share tab
* Click on the Allow Everyone rule and remove it
* Add a rule which gives Sales-Users (Specify under Principal) the Full Control option
##### Setting Group Policy to map the Share to S:/
* Select Tools
* Select Group Policy Management
* Expand the groups (Forest, Domains, david.local) until you find the SYS255 folder 
##### Creating Group Policy
* Right Click on the SYS255 Group
* Select Create a GPO in this domain, and Link it here
* Name it S Drive
* Select the GPO
* Go to the Security Filtering box and select Add 
* Enter the Sales-Users name
* Select the Authenticated Users group
* Select Remove
* Right click on the GPO and select Edit
##### Defining the Drive share
* In the Group Policy Management editor, select User Configuration, Preferences, Windows Settings, and then Drive Maps
* Right click and select New > Mapped Drive 
* Fill in the correct Location
* Set up the drive letter to be Existing, and S. 
* Select Show this drive. 
* Hit OK
###### NOTE: Remember to run gpupdate /force on the workstation to update group policy 