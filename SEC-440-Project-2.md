# Table of Contents
* [[Project 2 Reflection]]
* [[Project 2 Testing]]
* [[Project 2 Configuration]]
# Project 1 Journal
# DAY 1
* Added new network devices to vyos1 and vyos2 - attached the new devices to the OPT network
* Set up web02 
  - Networked as per the system inventory
  - Set /var/www/html/index.html to read as web02
  - Ran and enabled the httpd service
  - Allowed port 80 through the firewall
* Edited web01 
  - Set /var/www/html/index.html to read as web01
* Set up ha1 & ha2 
  - Networked to OPT network
  - Networked as per the system inventory
## VyOS setting up HA for the OPT network
* Add group 20 with the name optgroup