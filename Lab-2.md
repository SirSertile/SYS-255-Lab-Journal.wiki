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
#### Setting up AD-DS