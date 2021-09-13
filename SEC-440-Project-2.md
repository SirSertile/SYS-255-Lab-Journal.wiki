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
* Add an interface for opt
* Check the MAC interface and set the hw-id 
* Add vrrp group 20 with the name optgroup
* Set the vrrp interface to eth2 
* Set the virtual address to 10.0.6.1/24
* Set the priority on vyos1 to 200
* Set up NAT from OPT -> WAN
```
set nat source rule 10 description “NAT from OPT to WAN”
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 10.0.6.0/24
set nat source rule 10 translation address masquerade
```
* Set up DNS forwarding to the OPT network
```
set service dns forwarding allow-from 10.0.6.0/24
set service dns forwarding listen-address 10.0.6.1
```
## HAproxy
* Installed HAproxy on ha1 and ha2
* Read [this article](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/load_balancer_administration/install_haproxy_example1) 
* Also read [this article](https://upcloud.com/community/tutorials/haproxy-load-balancer-ubuntu/)
* Add this code to your /etc/haproxy/haproxy.cfg
```
frontend http
    bind *:80
    default_backend http_back
backend http_back
    balance roundrobin
    server web01 10.0.5.100:80 check
    server web02 10.0.5.101:80 check
```
* While configuring HAproxy, use tabs - *NOT SPACES*
* Remember to enable and restart the haproxy service
* Set up UFW 
```
sudo ufw allow http
```
## keepalived
* I read [this article](https://www.redhat.com/sysadmin/keepalived-basics)
* Install keepalived 
  - Keepalived uses the same vrrp setup as high-availability vrrp on VyOS, so this should feel familiar
* Set up the config file at /etc/keepalived/keepalived.conf
```
vrrp_instance ha_vrrp {
        state MASTER
        interface ens160
        virtual_router_id 51
        priority 200
        advert_int 1
        authentication {
              auth_type PASS
              auth_pass (your super secret vrrp password)
        }
        virtual_ipaddress {
              10.0.6.10/24
        }
}
```
* Note: this config is for ha1. Set the priority lower for ha2 and also set state to backup. 
* Restart and enable the keepalived service
## Setting up NAT
* We have a single IP for our web servers through keepalived
* Set this as the NAT address for our vyos boxes on port 80
```
set nat destination rule 10 translation address 10.0.6.10
```
