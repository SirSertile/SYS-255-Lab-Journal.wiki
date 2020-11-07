# Summary 
## Creating a CA 
* cd to ```/etc/pki/tls/misc```
* Create a new CA
  - ```./CA -newca```
  - Follow the prompts to create a new CA
  - **Remember your private key password**
  - Use these settings 
    * Country Name: US
    * State Name: Vermont
    * Locality Name: Burlington
    * Organization Name: Champlain College
    * Organizational Name: SEC350
    * Common Name : ca-(yourname)
## Generating a CSR
* SSH into web01 into a non-root user
* cd to your home directory 
  - ```cd $HOME```
* Generate a private key 
  - ```openssl genrsa -aes256 -out web01.secure.key```
* Remove the passphrase from the key 
  - ```openssl rsa -in web01.secure.key -out web01.key```
* Create the CSR
  - ```openssl req -new -key web01.key -out web01.csr```
  - Make sure to use the same settings as you used on your CA 
    * Country Name: US
    * State Name: Vermont
    * Locality Name: Burlington
    * Organization Name: Champlain College
    * Organizational Name: SEC350
    * Common Name : web-(yourname)
## Transferring the CSR to ca-david
* Our srv01 will act as the Registration Authority
* On srv01, run this command to pull the csr
  - ```scp (user)@(web01 address):(path to .csr file) .```
* On srv01, use scp to copy it to your CA
  - ```scp (.csr file) (user)@(CA address): ```
* Move that file to the /etc/pki/CA/newcerts directory
* Compare the web01.csr on the CA and web01 to ensure it wasn't changed. 
  - You can use cat and read the letters
  - You can use the ```md5sum``` command or the ```sha256sum``` command and then compare the file hashes
## Sign the .csr file
* On your CA, sign the .csr file 
  - ```openssl ca -in web01.csr -out web01.cert```
* Copy the file to the home directory as a .raw file
  - ```cp ./web01.cert $HOME/web01.raw```
* Trim off everything except the certificate (last 23 lines) 
  - ```tail -n 23 web01.raw > web01.cert```
## Transferring the CSR to web-david
* Our srv01 will act as the Registration Authority
* On srv01, run this command to pull the cert file
  - ```scp (user)@(ca address):(path to .cert file) .```
* On srv01, use scp to copy it to web01
  - ```scp (.cert file) (user)@(web01 address): ```
* Compare the web01.cert on the CA and web01 to ensure it wasn't changed. 
  - You can use cat and read the letters
  - You can use the ```md5sum``` command or the ```sha256sum``` command and then compare the file hashes
## Transferring the CA's Public Key to web-david
* Our srv01 will act as the Registration Authority
* On your CA, copy the cacert.pem file to the home directory
* Copy the file to the home directory as a .raw file
    - ```cp /etc/pki/CA/cacert.pem $HOME/cacert.raw```
* Trim off everything except the certificate (last 22 lines) 
  - ```tail -n 22 cacert.raw > cacert.pem```
* On srv01, run this command to pull the cacert.pem file
  - ```scp (user)@(ca address):(path to cacert.pem file) .```
* On srv01, use scp to copy it to web01
  - ```scp (cacert.pem file) (user)@(web01 address): ```
* Compare the cacert.pem on the CA and web01 to ensure it wasn't changed. 
  - You can use cat and read the letters
  - You can use the ```md5sum``` command or the ```sha256sum``` command and then compare the file hashes
## Setting up mod_ssl on web01
* Install mod_ssl
  - ```yum -y install mod_ssl```
* Create a directory for the SSL certificates
  - ```mkdir /etc/httpd/ssl```
* Copy all the SSL certificates to your new directory
* Change the permissions so the apache user can access it
```
sudo chown -R root:apache /etc/httpd/ssl
sudo chmod 640 /etc/httpd/ssl/*
```
* Edit the /etc/httpd/conf.d/ssl.conf file to reference the new files 
  - SSLCertificateFile should be the .cert file
  - SSLCertificateKeyFile should be the .key file
  - SSLCertificateChainFile should be the .cert file
* Uncomment the line with SSLCertificateChainFile
* Make SELinux recognize /etc/httpd as Apache configuration files
  - ```sudo restorecon -R /etc/httpd```
* Restart httpd
## Editing firewalls
* Check if https can go through the firewall on web01. If not, remedy this. 
* Check syslog to see if https traffic is getting stuck on the fw-mgmt firewall. If it is, add a rule allowing it. 
## Trusting your web server's certs
* You should be able to access your website via HTTPS, however it will still be untrusted. 
* On srv01, open up the Manage Computer Certificates app 
* Select Trusted Root Certification Authority > Certificates 
* Right click on Certificates and select All Tasks > Import...
* Go through the wizard and browse to the cacert.pem file 
## Locking down your CA 
* Open up the file at /etc/ssh/sshd_config with your favorite editor as sudo 
  - Change the Port to 2022
  - Change the PermitRootLogin to no
* Change selinux to recognize 2022 as the new port for ssh 
  - ```semanage port -a -t ssh_port_t -p tcp 2022```
  - You may have to install policycoreutils-python.x86_64
* Use firewall-cmd to open port 2022/tcp
* Restart sshd
* Your ssh attempts will be blocked by fw-mgmt. Alter the rule for ssh to permit port 2022
