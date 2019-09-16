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
* The config file is for dhcp is located at `/etc/dhcp/dhcpd.conf`
* nano into it as root
* Here is a sample config

```
subnet 10.0.5.0 netmask 255.255.255.0 { 
    option routers 10.0.5.2;
    option subnet-mask 255.255.255.0;
    option domain-name "david.local";
    option domain-name-servers 10.0.5.5;
    range 10.0.5.100 10.0.5.150;
    default-lease-time 3600;
    max-lease-time 14400;
}
```
###### Note: default and max lease time are in seconds. 3600s = 1 hour
##### Turning on DHCP services
* Run these commands as root
* `systemctl start dhcpd`
* `systemctl enable dhcpd`
* `systemctl status dhcpd`
##### Allowing DHCP through the firewall 
* `firewall-cmd --add-service=dhcp --permanent`
* `firewall-cmd --reload`
* `firewall-cmd --list-all`


