# Installing Windows Admin Center
* Wget the installer to fs01

```wget https://aka.ms/WACDownload```
* It may throw an error and request the UseBasicParsing argument. If so, use this command. 

```wget https://aka.ms/WACDownload -UseBasicParsing```
* Run the installer and generate a self-signed certificate 
```
msiexec /i <WindowsAdminCenterInstallerName>.msi /qn /L*v log.txt SME_PORT=443 SSL_CERTIFICATE_OPTION=generate
```
* Curl the log.txt file generated. You should see a line near the end of the file confirming the successful install. 
* Restart fs01
* To operate Windows Admin Center, access fs01:443 on your xubuntu-lan box. 
# Adding PCs
* To add your server, go to Add > Servers > Search Active Directory. 
* Look up the name of the server, or use wildcards.
* To add your PC, go to Add > Windows PCs > Search Active Directory. 
* Look up the name of the PC, or use wildcards.
# References
[Official Microsoft WAC Install guide](https://docs.microsoft.com/en-us/windows-server/manage/windows-admin-center/deploy/install)
https://adamtheautomator.com/download-windows-admin-center/