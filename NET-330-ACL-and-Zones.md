# Summary 
* Access Lists are used to create firewalls in Cisco IoS 
* Remember to put a statement permitting all as the last rule if you are blocking IPs individually
* There is an implicit ```deny all all``` as the final rule
# Standard Access-List
* [Reference](https://www.cisco.com/c/en/us/td/docs/app_ntwk_services/waas/waas/v401_v403/command/reference/cmdref/std_acl.pdf)
## What is it
* Allows to filter by source IP 
## Permit/Deny
```
(permit | deny) ([source-net] | host [source-ip]) (wildcard[optional]) 
```
## Tips
* There is an implicit ```deny all all``` as the last line 
# Extended Access-List
* [Reference](https://www.cisco.com/c/en/us/td/docs/app_ntwk_services/waas/waas/v401_v403/command/reference/cmdref/ext_acl.pdf)
## What is it
* Allows to filter by destination and source IP 

## Permit/Deny
### By IP 
```
(permit | deny) ip ([source-net] | host [source-ip] | any) (wildcard[optional]) ([source-net] | host [source-ip] | any)
```
### TCP/UDP
```
(permit | deny) (tcp | udp) ([source-net] | host [source-ip] (operator[port]) | any) (wildcard[optional]) ([source-net]| host [source-ip] (operator[port]) | any)
```
### ICMP
```
(permit | deny) icmp ([source-net] | host [source-ip] | any) (wildcard[optional]) ([source-net] | host [source-ip]| any)
```
## Tips
* There is an implicit ```deny ip all all``` as the last line 
# Applying an Access-List
* Select an interface to apply the access-list to
  - ```interface (interface name)```
* Select your access-list to apply
  - ```ip access-group (access-list name) (in|out)```