# Summary
## Setting up a CRL 
* SSH to your CA
* Enter root mode
  - ```sudo -i```
* cd to ```/etc/pki/```
* Create an empty CRL list
  - ```echo 1000 > CA/crlnumber```
  - ```openssl ca -gencrl```
## Creating a CSR on edge01
* Enable ssh access to edge-01
  - ```set service ssh listen-address 172.16.150.2```
* Commit and save
* Test ssh and log into fw-edge
* Enter root mode
  - ```sudo -i```
* Create a directory named cert under the /root directory and cd into it
* Run this command to create a CSR
  - ```openssl req -new -newkey rsa:2048 -nodes -keyout fw-edge.key -out fw-edge.csr```
* Fill in the fields as below
  - Country Name: US
  - State Name: Vermont
  - Locality Name: Burlington
  - Organization Name: Champlain College
  - Organizational Unit Name: SEC350
  - Common Name: fw-edge
  - Email Address: david@david.local
* Leave the other fields blank
* Transfer the .csr file to the CA's /etc/pki/CA/newcerts directory
* Sign the .csr file 
  - ```openssl ca -in fw-edge.csr -out fw-edge.cert```
* Transfer cacert.pem and fw-edge.cert back to fw-edge
* Move these files to the /root/cert directory
* Create a file with cryptographic parameters for OpenVPN in the /root/cert directory
  - ```openssl dhparam -out dh2048.pem 2048```
* Copy cacert.pem, dh2048.pem, and fw-edge.key to /config/auth
## Setting up openvpn vtun0 
* Enter configure mode on fw-edge
* Enter these commands 
```
set interfaces openvpn vtun0 mode server
set interfaces openvpn vtun0 persistent-tunnel
set interfaces openvpn vtun0 protocol udp

set interfaces openvpn vtun0 server push-route 172.16.150.0/24
set interfaces openvpn vtun0 server subnet 172.16.99.0/24
set interfaces openvpn vtun0 server name-server 172.16.150.5

set interfaces openvpn vtun0 tls ca-cert-file /config/auth/cacert.pem
set interfaces openvpn vtun0 tls cert-file /config/auth/fw-edge.cert
set interfaces openvpn vtun0 tls dh-file /config/auth/dh2048.pem
set interfaces openvpn vtun0 tls key-file /config/auth/fw-edge.key
```
* Commit and save
## Creating Zones and Firewalls for the new DMZ interface
* Create a zone for VPN
  - ```set zone-policy zone VPN```
* Associate the vtun0 interface with the new zone
  - ```set zone-policy zone VPN interface vtun0```
* Create firewalls for VPN and LAN/DMZ connectivity
```
set zone-policy zone VPN from DMZ firewall name LAN-to-DMZ
set zone-policy zone VPN from LAN firewall name LAN-to-VPN
set zone-policy zone LAN from VPN firewall name VPN-to-LAN
set zone-policy zone DMZ from VPN firewall name VPN-to-DMZ
```
* Set firewall rules to default-action drop and enable-default-log
```
set firewall name (firewall name) default-action drop
set firewall name (firewall name) enable-default-log
```
* Set rule 1 on DMZ-to-VPN and LAN-to-VPN to allow established traffic
* Set rule 10 on VPN-to-LAN to allow traffic to the splunk server on port 8000/tcp
* Set rule 20 on VPN-to-LAN to allow traffic to srv01 on port 53/udp
* Set rule 10 on VPN-to-DMZ to allow traffic to web01 on port 22/tcp to allow ssh
## Provisioning VPN Clients 
* Create a directory for rw-david's certificates under /etc/pki/CA
  - ```mkdir -p vpn/rw01```
* Create a CSR for rw-david
  - ```openssl req -new -nodes -keyout rw-david.pem -out rw-david.csr```
* Fill in the fields as below
  - Country Name: US
  - State Name: Vermont
  - Locality Name: Burlington
  - Organization Name: Champlain College
  - Organizational Unit Name: SEC350
  - Common Name: rw-david
  - Email Address: david@david.local
* Sign the certificate 
  - ```openssl ca -in rw-david.csr -out rw-david.cert```
## Secure transfer of the certs 
* Create a folder to move the certs into 
* Copy the cacert.pem file into it 
* Zip the folder
  - ```zip -er client_keys.zip (folder of certs)```
  - Remember to write down the password name 
* scp the file to the SEC350 Class web server
  - ```scp client_keys.zip (cyber.local login)@cyber.local@10.0.17.3```
* ssh to the SEC350 Class web server to verify the files you sent exist on the server
## Configuring VPN on rw01
* Use scp to pull the files down from the SEC350 Class Web Server
  - ```scp (cyber.local login)@cyber.local@10.0.17.3:~/client_keys.zip .```
* Unzip the keys
  - ```unzip client_keys.zip```
  - Reference the password you created to lock the zip file
* Open the Network Connections window and create a connection. Set the type to OpenVPN. 
  - If OpenVPN is not an option, install network-manager-openvpn-gnome and then restart the network-manager service. 
* Provide the appropriate information for the gateway 
* Select the appropriate CA cert, user cert, and user key. 