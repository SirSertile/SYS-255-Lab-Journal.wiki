#### Summary
#### Setting up AD01 
* [[Set up DHCP Services on Windows Server]]
#### Setting up web-01 
* Log into root account
* nano into the /etc/ssh/sshd_config file
* add the PermitRootLogin NO flag under authentication
* Use nmtui to set the ip to 10.0.5.4
* Set the default gateway to 10.0.5.2
* Set the DNS server to 10.0.5.6
* Set the hostname to david-web
* Add a user and define a password
* use the usermod -aG command to add this user to the wheel group
#### Setting up httpd
* Use yum to install the httpd package
##### Allowing services through the firewall 
* `firewall-cmd --add-service=http --permanent`
* `firewall-cmd --add-service=https --permanent`
* `firewall-cmd --reload`
* `firewall-cmd --list-all`
##### Making a fancy web screen
* Enable and restart the httpd service
* Comment out all the lines in the /etc/httpd/conf.d/welcome.conf file to disable the default page
* Create a html file in the /var/www/html/ folder
##### Making a fancy PHP script
* Install PHP with yum 
* Restart httpd
* Create a php script in the /var/www/html/ folder
##### Joining domain 
* [[Joining a windows domain on Linux]]