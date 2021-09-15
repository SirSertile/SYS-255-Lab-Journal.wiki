# Testing Requirements/
* On xubuntu-wan, curl your vyos virtual IP address.  This should take you to the active web server via a fully redundant link.
* Bring down the active router
* Repeat the curl test
* Bring down the active web server
* Repeat the curl test
* Bring down the active proxy server
* Repeat the curl test
