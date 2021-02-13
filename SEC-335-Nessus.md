# Starting Nessus
* Enable and run the nessusd service
* Open localhost:8834 to access the web interface
# Policies
* These are "templates" for each scan
* Usually disable checking "Test the local host"
* Also usually disable the "Local Security Checks" for each OS. These work if you can access the server
## Privilege Credential Scanning
* When you are creating a policy, go to Host - SSH
* Add an authentication method
* Pick the appropriate authentication method 
# Scans
* Select a host and a policy to run the scan. 
* When it is finished, you can filter the results and export as a CSV, XML, or HTML file 
