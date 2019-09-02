#### Summary
Configured [[AD-DS]] on Windows Server 2019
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