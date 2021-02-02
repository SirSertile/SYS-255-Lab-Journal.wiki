# CLI tools in Kali 
## theHarvester
* Needs to be run as sudoer
```
-d # Specifies a domain or a company name
-b # Specifies a source for searching. (google, bing, all)
-f # Used to save an HTML or XML file. This doesn't work 
```
theHarvester is a search utility used to discover links over multiple sources
## dnsrecon
```
-d # Specifies a domain
-a # Specifies to use AXFR to do zone transfers
```
dnsrecon is used to query DNS servers to get DNS records that are associated with the domain - This allows you to find mail servers and other associated IPs.
## metagoofil 
```
-d # Specifies a domain
-t # Specifies a filetype to look for 
-l # Specifies the number of the files to retrieve
-o # Specifies a folder to send all the retrieved files to 
```
Metagoofil is used to download files from a specific domain. It searches for the specific filetype, and can be configured to download or just pull the URLs for each file. 
# Sites
## Netcraft.com
This site allows you to search for information about a site. 