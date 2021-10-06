# Table of Contents
* [[Project 4 Reflection]]
* [[Project 4 Testing]]
* [[Project 4 Configuration]]
# Project 4 Journal
# DAY 1
* Okay, buckle in. According to [this article](https://towardsdatascience.com/high-availability-mysql-cluster-with-load-balancing-using-haproxy-and-heartbeat-40a16e134691) I can use haproxy. I've put the u1 and u2 in the opt network for convenience. I can just tweak the haproxy files (hopefully) to get a unified virtual IP for my backend. Everything here *SHOULD* look the same as my project 2, to a degree. 
  - I'll have to install keepalived on u1 and u2.
* Networking the new boxes (u1, u2) as per the [System Inventory](https://github.com/SirSertile/SYS-255-Lab-Journal/wiki/SEC-440-System-Inventory).
  - Put them on the OPT network 
  - Network with netplan
```
ens160:
  addresses:
    - 10.0.6.(21 or 22)/24
  nameservers:
    addresses: [10.0.6.1]
  gateway4: 10.0.6.1
```
* sudo netplan apply 
## Tweaking HAproxy on ha1 and ha2
* Open up /etc/haproxy/haproxy.cfg and add these lines
```
frontend mysql
    bind *:3306
    default_backend mysql_back
backend mysql_back
    balance roundrobin
    server u1 10.0.6.21:3306 check
    server u2 10.0.6.22:3306 check
```
* If you curl it & get a 503 error, that's a win. That means that there's no server able to handle the request, but that the haproxy goes somewhere! If it gives a connection refused error, it's actually broken. 
# DAY 2
## Install MySQL
* Install MySQL.