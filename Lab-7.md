#### Summary
#### Setting up AD01 
* [[Set up DHCP Services on Windows Server]]
#### Setting up web-01 
* Log into root account
* nano into the /etc/ssh/sshd_config file
* add the PermitRootLogin NO flag at the end 
* Use nmtui to set the ip to 10.0.5.4
* Set the default gateway to 10.0.5.2
* Set the DNS server to 10.0.5.6
* Set the hostname to david-web
* Add a user and define a password
* use the usermod -aG command to add this user to the wheel group