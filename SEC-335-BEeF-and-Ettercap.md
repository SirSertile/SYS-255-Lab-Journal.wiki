# BEeF
* TheBEeF directory is /usr/share/beef-xss
* Start beef with ./beef start
  - Default port BEeF's web interface runs on is 3000
* If you are getting API Fire Errors or XSSRAYS errors, you can disable Requester and XSSRays Extensions in the beef-xss/config.yaml file
# Ettercap 
* DNS poisoning
```
ettercap -T [target1] [target2] -P dns_spoof -q  -M arp:remote
  Targets are IP addresses, and must be enclosed by slashes, as seen below
  Double trailing slashes is important!
ettercap /192.168.11.2// /192.168.11.23// 
-M - specifies the mitm attack type
arp:(remote/oneway) - arp spoofing 
icmp - Has options for ICMP redirection
dhcp - Has options for DHCP spoofing
port - Has options for port stealing
-q - quiet mode (does not print packet contents) 
-C - ncurses based gui mode
-D - daemonize ettercap (runs in background)
-P - specifies a plugin
```