# Nmap
## Host Discovery 
```
-Pn # Disables the Ping Scan
      # Usually used in conjunction with -iL, 
      # because you already know if those hosts are up 
      # if you created the file from a previous scan
-sn # Disables port scanning
      # Usually used for initial host detection
```
### Alternate methods of host discovery 
``` 
arpdiscover -r # Uses ARP to find hosts on the network 
fping -g # Takes an IP list or subnet mask and network address
```
## Port Scanning
```
-p # Allows you to specify the ports
     # - scans all the ports
     # The ports can be a range or separated by commas
-F # Picks common ports to scan
-sV # Does more in depth scan on the services running to identify them
```
## Port Scan Types
```
-sS # Syn scan - sends syn packets
-sT # Connect scan - tries to connect
-sU # UDP scan
```
## NMAP Scripts
```
-sC # Enables scripting mode 
    # You can pass it a list of categories, filenames, or expressions
```
* (More in-depth knowledge)[https://nmap.org/book/nse-usage.html]