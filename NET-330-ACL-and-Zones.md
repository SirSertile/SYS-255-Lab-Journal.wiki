# Summary 
* Access Lists are used to create firewalls in Cisco IoS 
# Standard Access-List
* [Reference](https://www.cisco.com/c/en/us/td/docs/app_ntwk_services/waas/waas/v401_v403/command/reference/cmdref/std_acl.pdf)
## What is it
* Allows to filter by source IP 
## Permit/Deny
### By IP 
### TCP/UDP
### ICMP
## Tips
* There is an implicit ```deny all all``` as the last line 
# Extended Access-List
* [Reference](https://www.cisco.com/c/en/us/td/docs/app_ntwk_services/waas/waas/v401_v403/command/reference/cmdref/ext_acl.pdf)
## What is it
* Allows to filter by destination and source IP 

## Permit/Deny
### By IP 
### TCP/UDP
### ICMP
## Tips
* There is an implicit ```deny ip all all``` as the last line 
# Applying an Access-List
* Select an interface to apply the access-list to
  - ```interface (interface name)```
* Select your access-list to apply
  - ```ip access-group (access-list name) (in|out)```