# Why Softether and Splunk?
I chose to implement the Softether VPN to secure Splunk's communications. Splunk is a powerful SIEM to aggregate logs. This use case could be used to connect multiple sites with a site-to-site VPN to a remote Splunk instance for logging of data. Additionally, instead of having to deal with complex routing structures and ports for Splunk, we just have to connect to the VPN. Additionally, as Splunk logs sensitive data, intercepting Splunk traffic could be a potential information goldmine for attackers. If secured with a VPN, the packets will have Splunk's encryption along with the security of a VPN that attackers would have to penetrate in order to access this information. 
# Post-Setup 
After setting this up, Splunk should work successfully. As VPNs add another NIC, the hostnames and IPs will be the original ones, and will be logged in splunk appropriately. Additionally, this allows you to integrate additional remote systems seamlessly. If you port forward Softether, you can VPN in additional computers from a remote site, allowing you to log BYOD assets or systems that are used in remote work. 
# AWS setup
* Make sure the 80/tcp and 443/tcp ports are open.
# Installing Softether 
## Xubuntu-lan ( client ) 
* Install essential build tools on xubuntu-lan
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
* Untar the file 
* cd to the vpnserver file and run the makefile as sudo
* Move the vpnserver files to local
```
cd ..
mv vpnserver /usr/local
cd /usr/local/vpnserver/
chmod 600 *
chmod 700 vpnserver
chmod 700 vpncmd
```
* Also download the vpn client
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
# Connecting as the client
* Run the command
```
netstat -rn
```
* Note down the routes
* Run the command
```
dhclient (vpn interface name)
```
* Run the command
```
netstat -rn
```
* Remove the route for all traffic created by dhclient
```
ip route del default via (ip address) 
```
# Connecting the server interface
* You will have to edit the netplan file at /etc/netplan
* Add an additional interface for vpn_vpn
```
vpn_vpn:
  dhcp4: false
  dhcp6: false
  addresses: 
    - 192.168.30.2/24
  nameservers:
    addresses: 192.168.30.1
  routes:
    - to: 192.168.30.0/24
      via: 192.168.30.2
```
* Now you have an interface to connect to for our splunk instance
# Installing Splunk on AWS01
* Wget this file
```
wget -O splunk-8.2.3-cd0848707637-linux-2.6-amd64.deb 'https://download.splunk.com/products/splunk/releases/8.2.3/linux/splunk-8.2.3-cd0848707637-linux-2.6-amd64.deb'
```
* Unpack it with dpkg
```
dpkg -i (splunk file)
```
* cd to /opt/splunk and run the following
```
sudo ./splunk --accept-license start
```
* Open 192.168.30.2:8000 from xubuntu-lan's web browser
# Installing Splunk UF on web01
## Installing VPN client 
* Install the VPN client as you did with xubuntu-lan 
* Instead of build-essentials with apt, install the following
```
yum install gcc gcc-c++ kernel-devel make
```
## Static IP addressing 
* Make a copy /etc/sysconfig/network-scripts/ifcfg-ens192 and name it ifcfg-vpn
* Edit the device and name lines to be vpn_vpn, and assign it the appropriate gateway and DNS. Make the IP 192.168.30.3
## Installing UF 
* Download the universal forwarder 
```
wget -O splunkforwarder-8.2.3-cd0848707637-linux-2.6-x86_64.rpm 'https://download.splunk.com/products/universalforwarder/releases/8.2.3/linux/splunkforwarder-8.2.3-cd0848707637-linux-2.6-x86_64.rpm'
```
* Install it with rpm 
```
sudo rpm -ivh (splunk forwarder .rpm file)
```
## Configuring UF to ingest logs
* On the xubuntu-lan box, visit the splunk install at 192.168.30.2:8000 
* Navigate to Settings > Forwarding and receiving > Receive Data > Add new
* Add post 9997/tcp
## Ingesting logs with UF
* Run the command ```./splunk add monitor /var/log/httpd/access_log```