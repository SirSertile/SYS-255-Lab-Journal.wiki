# AWS setup
* Make sure 80/tcp is open. T
# Installing Softether 
## Xubuntu-lan ( client ) 
* Install essential build tools
```
apt-get install build-essential -y
```     
* Run apt-get update and download this file (Softether VPN > Linux > AMD 64bit)
```
wget https://github.com/SoftEtherVPN/SoftEtherVPN_Stable/releases/download/v4.38-9760-rtm/softether-vpnclient-v4.38-9760-rtm-2021.08.17-linux-x64-64bit.tar.gz
```
* Untar the file 
* cd to the vpnclient file and run the makefile as sudo
* Move the vpnclient files to local
```
cd ..
mv vpnclient /usr/local
cd /usr/local/vpnclient/
chmod 600 *
chmod 700 vpnclient 
chmod 700 vpncmd
```
## AWS01
* Allow port 8888/tcp to be accessed in the Amazon Security groups 
* Install essential build tools
```
apt-get install build-essential -y
```     
* Run apt-get update and download this file (Softether VPN > Linux > AMD 64bit)
```
wget https://github.com/SoftEtherVPN/SoftEtherVPN_Stable/releases/download/v4.38-9760-rtm/softether-vpnserver-v4.38-9760-rtm-2021.08.17-linux-x64-64bit.tar.gz
```
## Starting and configuring vpnserver
* Run ```/usr/local/vpnserver/vpnserver start ```
* Run ```/usr/local/vpnserver/vpncmd ```
  - Select 3 to verify the installation
  - If the installation is clean, select 1 to enter config mode
* In config mode, create a new hub 
```
HubCreate VPN
```
* Select the hub
```
Hub VPN
```
* Enable SecureNAT
```
SecureNatEnable
```
## Create the user 
* On the server's vpncmd, create the user
```
UserCreate splunk
UserPasswordSet splunk
```
## Connect from xubuntu-lan
* Open the vpncmd on xubuntu-lan
* Create a Nic
```
NicCreate vpn
```
* Create an account (this is a connection, not a login account)
```
AccountCreate splunk
```
* This will guide you through filling out the information for the vpn server to connect to 
* Set the password
```
AccountPasswordSet splunk
```
* This is the password you set up for the connection on the splunk server. 
* Activate the connection
```
AccountConnect splunk
```
* To check the status, use the AccountStatusGet command.
# TODO
* Configure routes through the VPN 
* yo 
https://forum.vpngate.net/viewtopic.php?t=4143

# Installing Splunk on xubuntu-lan
# Installing Splunk UF on AWS01
## Installing Apache2
## Configuring UF to ingest logs
## Ingesting logs with UF