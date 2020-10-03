# Summary
## Configuring log01 to accept logs
* Open TCP port 514
  - ```firewall-cmd --add-port=514/tcp --permanent```
  - ```firewall-cmd --reload```
* Go into the splunk webpage and select Settings > Data Inputs > TCP > New Local TCP 
  - Port: 514/tcp
  - Source Type: Structured > _json
  - Create a new index named windows-json
  - Index: windows-json
## Setting up mgmt01
* Download and install nxlog-ce
* Set up a manual proxy server
* Select "Don't use the proxy server for local (intranet) addresses"
* Set the information for our proxy01 server at 172.16.50.4:3128
* Add the address of the log01 server 172.16.200.10 as an exception to the proxy server.
## Configuring nxlog on mgmt01
* Open the C:/Program Files (x86)/nxlog/conf folder
* Create a backup of nxlog.conf
* Disable the proxy server
* Download the nxlog.conf at 10.0.17.3/sec350-FA20/
* Move it to C:/Program Files (x86)/nxlog/conf
* Open Services and restart nxlog