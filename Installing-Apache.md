##### Installing Apache
* Use yum to install the httpd package
##### Allowing services through the firewall 
* `firewall-cmd --add-service=http --permanent`
* `firewall-cmd --add-service=https --permanent`
* These commands allow the http and https services through by name instead of by ports. `--permanent` ensures the commands stay past a restart
* `firewall-cmd --reload`
* `firewall-cmd --list-all`
* Listing the rules should show allowing rules with HTTP and HTTPS by name. 
* To make sure everything is restarted, run `systemctl restart httpd`