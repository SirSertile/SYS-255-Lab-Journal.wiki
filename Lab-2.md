#### Summary
Configured [[AD-DS]] on Windows Server 2019
AD01 machine
#### Setting up Windows Server 2019
##### Initial Setup
* Start the VM 
* Ignore the product key input field
* Set Administrator Password
##### Set up Networking
* Open Server Manager from Start Menu
###### Note: Server Manager may already be running. 
* Select the Network Connection. This will open the network connections. 
* Follow the steps at [[Setting Static IP]]
* Set the IP Address to 10.0.5.5/24
* Set the Gateway as 10.0.5.2
* Set the DNS as 10.0.5.2
##### Setting up AD-DS
* Run Server Manager
* Select Manage in the upper right hand corner
* Select Add Roles and Features
###### Note: follow the default configuration unless specified in the next steps.
* Select Active Directory Domain Services
* Select Include management tools (if applicable)
* Click Add Features
##### Promoting to Domain Controller
* Select the flag in the upper right hand corner. This should have a warning triangle. 
* Select Promote this Server to a Domain Controller
* Select the Add a new forest option
* Set the name of the forest to be firstname.local
* Set a DSRM password 
###### Note: this is the password used to recover the directory.
###### Note: A Top Level Domain(TLD) error will occur.  This is AOK
* Restart the machine
###### Note: The Preferred DNS will change to 127.0.0.1 (loopback). This is OK as well. This means the DNS server now becomes the DNS server for itself. 
##### New DNS record
* Select DNS in Server Manager
* Right click on the domain and select DNS Manager
* Open Forward Lookup Zones. Right click on firstname.local
* Click New Host (A or AAAA) 
###### Note: Reference [[DNS]] to view an explanation on why A or AAAA record
* Set the name of the entry (fw01-firstname for the firewall, wks01-firstname for the workstation) 
* Set the IP
* Select Create associated pointer (PTR) record
* Select Add Host
###### You will get an error about no Reverse Lookup Zone. Is OK. 
* Open Reverse Lookup Zones.
* Right click on it and select New Zone. 
* Input the network ID (10.0.5)
* Go back to the A records. 
* Uncheck the Update PTR record option
* Hit apply
* Recheck the Update PTR record option
* Hit OK
###### Note: Repeat this process for each record you want to add reverse lookup for. 
##### Adding Domain users
* Click on AD-DS in Server Manager
* Right click on the server name. 
* Click Active Directory Users and Computers
* Select Users
* Right click on Users
* Go to new and select User
* Fill in information for a user (firstname.lastname or firstname.lastname-adm for an administrator) 
* Uncheck User must change password at next login
##### Making an Admin Account
* Right click on the user you want to make an admin and select Add to a group ... 
* Type Domain Admins into the object names to select box
* Hit Check Names
* Hit Ok 
#### Setting up Workstation (On WKS01)
##### Setting up DNS
* Follow the steps at [[Setting Static IP]]
* Set the Preferred DNS server to that of the ad01 server (10.0.5.5)
* Make sure in VMware that both the ad01 and wks01 are on the LAN segment, not the WAN segment
* Try ping/nslookup something on the domain
##### Setting up the computer to be on the domain
* Search for Computer 
* Select This PC
* Select Change name/Add Domain
* Select Change
* Click the domain button and hit OK 
* Login with an admin account on the domain 
* Restart the workstation 