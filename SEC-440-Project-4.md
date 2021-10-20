# Table of Contents
* [[Project 4 Reflection]]
* [[Project 4 Testing]]
* [[Project 4 Configuration]]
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
* Edit wp-config.php on both of the web boxes and add the information 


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
* Install MySQL with apt
```
sudo apt-get install mysql-server mysql-client
```
* Edit the /etc/mysql/mysql.cnf file on u1 and u2 to include these lines
```
[mysqld]
bind-address    = 10.0.6.(21 or 22)
server_id           = (1 or 2)
log_bin             = /var/log/mysql/mysql-bin.log
log_bin_index       = /var/log/mysql/mysql-bin.log.index
relay_log           = /var/log/mysql/mysql-relay-bin
auto-increment-increment = 2
auto-increment-offset = 2
```
* Restart mysql and check if it is running with ss
* Default passwords are output to the log at /var/log/mysqld.log
* Change your password in mysql so you can remember it
  - ```SET PASSWORD FOR 'root'@'localhost' = 'MYSQL1!password';```
  - I set my password to MYSQL1!password to satisfy password security policy from mysql
## Set up a user to replicate between mysql instances
* This is where it gets a bit tricky. Create the user with the OTHER server's IP
```
CREATE USER 'replicauser'@'(other server's IP)'; 
GRANT REPLICATION SLAVE ON *.* TO 'replicauser'@'(other server's IP)' IDENTIFIED BY '(password)';
```
## Defining master/slave servers
* Because of how numbers work, u1 is going to be the master server and u2 will be the slave server for this tutorial. 
* Run ```SHOW MASTER STATUS;``` on u1's mysql terminal. The File and Position info are important for the next step. 
* On u2's mysql terminal run the following commands.
```
STOP SLAVE;
CHANGE MASTER TO master_host='(Other server's IP)', master_port=3306, master_user='replicauser', master_log_file='(File from other server)', master_log_pos=(Position from other server), master_ssl=1;
START SLAVE;
```
* Repeat the process on u1, and set u2 as the master.
## Testing replication
* Create a test database on u1.
```CREATE DATABASE TESTDB;```
* Show the tables in TESTDB on u2
```SHOW TABLES IN TESTDB```
* If it says "Empty Set", that means the database has replicated, but is still empty. This is good! If it gives you a Error 1049 "Unknown Database", this means the database hasn't replicated. 
## DAY 2.5 
* Scrap the whole haproxy idea, we are trying keepalived now. 
## Install & Configure keepalived
* Install keepalived with apt
* Edit /etc/keepalived/keepalived.conf to contain these lines
```
vrrp_instance ha_vrrp {
        state MASTER
        interface ens160
        virtual_router_id 55
        priority 200
        advert_int 1
        authentication {
              auth_type PASS
              auth_pass (your super secret vrrp password)
        }
        virtual_ipaddress {
              10.0.6.20/24
        }
}
```
* Note: this config is for u1. Set the priority lower for u2 and also set state to backup.
* Restart and enable the keepalived service
# Day 3 
## Install Mysql
* Wget the mysql rpm package from the site
```
wget https://dev.mysql.com/get/mysql80-community-release-el7-3.noarch.rpm
```
* Install the package with yum 
```
sudo rpm -ivh mysql80-community-release-el7-3.noarch.rpm
sudo yum install mysql-server
```
* Edit the /etc/mysql/mysql.cnf file on u1 and u2 to include these lines
```
[mysqld]
bind-address    = 10.0.5.(100 or 101)
ssl_ca=/var/lib/mysql/ca.pem
ssl_cert=/var/lib/mysql/server-cert.pem
ssl_key=/var/lib/mysql/server-key.pem
require_secure_transport=ON
server_id           = (1 or 2)
log_bin             = /var/lib/mysql/mysql-bin.log
log_bin_index       = /var/lib/mysql/mysql-bin.log.index
relay_log           = /var/lib/mysql/mysql-relay-bin
auto-increment-increment = 2
auto-increment-offset = 2
[client]
ssl-ca=/var/lib/mysql/client-cert.pem
ssl-cert=/var/lib/mysql/client-cert.pem
ssl-key=/var/lib/mysql/client-key.pem
```
* Run the mysql_ssl_rsa_setup command as sudo
* Restart mysql and check if it is running with ss
* The default passwords are stored in /var/log/mysqld.log
  - I set the passwords to MYSQL1!password for this demo
## Set up a user to replicate between mysql instances
* This is where it gets a bit tricky. Create the user with the OTHER server's IP
```
CREATE USER 'replicauser'@'(other server's IP)' IDENTIFIED BY 'REP1!password'; 
ALTER USER 'replicauser'@'(other server's IP)' REQUIRE SSL;
GRANT REPLICATION SLAVE ON *.* TO 'replicauser'@'(other server's IP)' IDENTIFIED BY '(password)';
```
## Defining master/slave servers
* Because of how numbers work, web01 is going to be the master server and web02 will be the slave server for this tutorial. 
* Run ```SHOW MASTER STATUS;``` on web01's mysql terminal. The File and Position info are important for the next step. 
* On web02's mysql terminal run the following commands.
```
STOP SLAVE;
CHANGE MASTER TO master_host='(Other server's IP)', master_port=3306, master_user='replicauser', master_log_file='(File from other server)', master_log_pos=(Position from other server), master_password='(password for replicauser)';
START SLAVE;
```
* Repeat the process on web01, and set web02 as the master.
## Testing replication
* Create a test database on web01.
```CREATE DATABASE TESTDB;```
* Show the tables in TESTDB on web02
```SHOW TABLES IN TESTDB```
* If it says "Empty Set", that means the database has replicated, but is still empty. This is good! If it gives you a Error 1049 "Unknown Database", this means the database hasn't replicated. 
## Installing Wordpress
* Curl wordpress.org/latest.tar.gz to the web boxes to /var/www/html and unzip it.
* Install php 
```
yum install http://rpms.remirepo.net/enterprise/remi-release-7.rpm -y
yum-config-manager --enable remi-php73

```
* Add a database & a user to the mysql database
```
CREATE DATABASE wordpress;
CREATE USER wpuser;
SET PASSWORD FOR wpuser='(somepassword)';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wpuser'@'%';
```
* Edit wp-config.php on both of the web boxes


## FINAL INSTRUCTIONS
* Add databases to u1&u2
* Link databases
* Add wordpress to u1&u2
* Reload firewall on ha1/ha2 with 443
* FIX MYSQL REPLICATION BROKEN?
## FINAL FINAL INSTRUCTIONS
* Install mariadb and mariadb-server
* Start the mariadb service