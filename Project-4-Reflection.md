I started by working with haproxy, keepalived, and mysql. I tried this with U1/2 and setting up master/replica replication, but ran into some extreme issues. I pivoted to working on the web01 and web02 boxes with MariaDB and replication. However, I constantly had issues with master/replica replicawtion not working. After struggling for a week, I talked to Devin and switched my focus to MariaDB and Galera Cluster. 
After struggling for a few more days after getting Galera Cluster set up, I asked Joe about what I should do, and he suggested I try diagnosing SElinux issues. 

Issue 1:
Round-robin connection could disconnect sql sessions or other stateful protocols
Solution:
I could implement a stateful version of load balancing

Issue 2: 
There is a limited amount of redundancy with Galera cluster - Loss of 2 boxes brings the entire network down
Solution:
I could have a warm/cold backup system with 2-3 in the warm state and 1-2 cold backups just in case

Issue 3: 
Galera cluster connections are unencrypted

Solution:
Follow [Galera cluster's documentation](https://mariadb.com/kb/en/securing-communications-in-galera-cluster/) to encrypt communications between the systems. This would require me to create SSL certs. 

