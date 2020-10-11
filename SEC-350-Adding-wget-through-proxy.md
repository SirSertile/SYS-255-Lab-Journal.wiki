# Summary
## Editing /etc/wgetrc
* Open /etc/wgetrc on web01
* Set the lines for https_proxy and http_proxy to the proxy01-david.sec350.local 
## Editing /etc/squid/squid.conf
* Open /etc/squid/squid.conf on proxy01
* Add a line that says ```http_access allow dmz```
* This allows the DMZ machines to access the web through the proxy.