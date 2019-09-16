#### Summary
#### Setting up AD01 for SSH
##### Disabling IE Enhanced Security Configuration
* Open Server Manager
* Select Local Server
* In the Properties bar, there should be a line labeled IE Enhanced Security Configuration. 
* Select Off
* Select the Off radio button under the Administrators: section. 
* Select OK
##### Install PuTTY
* [Install PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)
##### Log into the DHCP server with SSH
* Run PuTTY and fill in the Host Name field with the name of your DHCP server (dhcp01)
* Login using your admin credentials
##### Set up DHCP 
* Run `sudo yum install dhcp`

