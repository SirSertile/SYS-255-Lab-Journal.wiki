# Summary
* Big things to remember
  - `man req` for making keys
  - `man ca` for signing .crt files
## Web Server
### Set up HTTPD
* Install httpd
* Enable httpd
* Restart httpd
* Allow httpd through the firewall
* Reload firewall
### Prepare for SCP
* Allow port 22 through the firewall
* Make sure SSHD is running
### Generate a cert request
* `openssl req -newkey rsa:2048 -keyout <keyfilename.key> -out <csrname.csr>`
* Openssl request 
### Transferring file to CA
* Send the file using SCP to the CA
* `scp <filename> <remoteuser>@<remoteip>:<fullyqualifiedfilepath>`
## CA Server
* cd /etc/pki/CA
* su - 
* echo 1000 > serial
* Create /etc/pki/CA/index.txt
* `openssl genrsa -des3 -out <CA key name.key>`
* Creates the private key for the CA
* Create the X509 certificate
* `openssl req -new -x509 -key <cakey.pem> -out <cacert.pem>`
* Sign the request
* `openssl ca -in <webreq.csr> -out <webreq.crt>`
* Send the .crt file and cacert.pem to the web server with scp
## Setting up HTTPS
* Install mod_ssl
* Web Server certificate: /etc/pki/tls/certs
* Web server private key: /etc/pki/tls/private
* Update /etc/httpd/conf.d/ssl.conf
 - Find SSLCertificateFile and make sure the path and filename match your certificate file
 - Find SSLCertificateKeyFile and make sure the path and filename match your key file
* Open port 443 on the firewall