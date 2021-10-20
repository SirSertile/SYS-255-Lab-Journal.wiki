# Table of Contents
* [[Project 4 Reflection]]
* [[Project 4 Testing]]
# Project 4 Journal
# GALERA CLUSTER TIME
* Networking the new boxes (u1, u2, u3) as per the [System Inventory](https://github.com/SirSertile/SYS-255-Lab-Journal/wiki/SEC-440-System-Inventory).
  - Put them on the OPT network 
  - Network with netplan
```
ens160:
  addresses:
    - 10.0.6.(21,22,23)/24
  nameservers:
    addresses: [10.0.6.1]
  gateway4: 10.0.6.1
```
* sudo netplan apply 
* Update & upgrade apt packages
* Install mariadb-server
* Create the file at /etc/mysql/mariadb.conf.d/galera.cnf with this contents
```
bind-address=0.0.0.0
default_storage_engine=InnoDB
binlog_format=row
innodb_autoinc_lock_mode=2

# Galera cluster configuration
wsrep_on=ON
wsrep_provider=/usr/lib/galera/libgalera_smm.so
wsrep_cluster_address="gcomm://10.0.6.21,10.0.6.22,10.0.6.23"
wsrep_cluster_name="gcluster"
wsrep_sst_method=rsync

# Cluster node configuration
wsrep_node_address="(IP address of box)"
wsrep_node_name="(u1-3)"
```
* On u1, run ```sudo galera_new_cluster```
  - If you have to restart it, edit /var/lib/mysql/grastate.dat to have the value safe_to_bootstrap: 1
* Start mariad
## Setting up HAproxy boxes
* Edit the /etc/haproxy/haproxy.cfg file to have these lines
```
frontend mysql
    bind *:3306
    default_backend mysql_back
backend mysql_back
    balance roundrobin
    server u1 10.0.6.21:3306 check
    server u2 10.0.6.22:3306 check
    server u3 10.0.6.23:3306 check
```
* This should set up 10.0.6.10:3306 to redirect to our HAproxy load balancer
## Configuring port forwarding on vyos
* We need to configure port forwarding so that web servers can access 10.0.5.1:3306 and get to the galera cluster
* Add a new rule - you can copy the rule for the web forwarding to a new rule
* Mine looks like this
```
rule 12 {
  description "Port forwarding mysql to mysql cluster"
  destination {
    port 3306
  }
  inbound-interface eth1
  protocol tcp
  translation {
    address 10.0.6.10
    port 3306
  }
}
```
* Commit and save. 
## Installing Wordpress
* Install mysql, which should install mariadb on centos 7
https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-centos-7
* Curl wordpress.org/latest.tar.gz to the web boxes to /var/www/html and unzip it.
* Install php 
```
yum install http://rpms.remirepo.net/enterprise/remi-release-7.rpm -y
yum-config-manager --enable remi-php72
yum install php php-common php-opcache php-mcrypt php-cli php-gd php-curl php-mysql –y
```
* Add a database & a user to the mysql database
```
CREATE DATABASE wordpress;
CREATE USER wpuser;
SET PASSWORD FOR wpuser='(somepassword)';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wpuser'@'%';
```
* Edit wp-config.php on both of the web boxes and add the information for wordpress.
* Allow httpd to communicate through selinux with the command
```setsebool -P httpd_can_network_connect 1```
* Restart httpd 
* Visit the local address of web01 and walk through the wordpress installation process
* Change the site ID and set it to the external IP