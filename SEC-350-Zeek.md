# Summary
## Setting up zeek-david
* Attach one interface to the DMZ and one to MGMT
* Change the hostname to zeek-david
* Set the DMZ interface to 172.16.50.4 
* Set the MGMT interface to 172.16.200.13
* Ubuntu uses [netplan](https://vitux.com/how-to-configure-networking-with-netplan-on-ubuntu/)
* Reconfigure for cloud-init
```
dpkg-reconfigure cloud-init
apt-get purge cloud-init
mkdir backup
mv /etc/cloud ~/backup/cloud-lib
```
## Installing Zeek
* Update your apt repositories and install ntp
* Enable ntp as a service and start it 
* Synchronize the date
  - ```ntpq -p```
* Check the date
  - ```date```
* Add the zeek repository and install zeek
```
echo 'deb http://download.opensuse.org/repositories/security:/zeek/xUbuntu_18.04/ /' | sudo tee /etc/apt/sources.list.d/security:zeek.list
curl -fsSL https://download.opensuse.org/repositories/security:zeek/xUbuntu_18.04/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/security_zeek.gpg > /dev/null
sudo apt update
sudo apt install zeek-lts
```
  - Running ```apt upgrade``` and ```apt autoremove``` helps sometimes
## Setting up Zeek 
### Path variable 
* Add this line to .bashrc 
  - ```export PATH=$PATH:/opt/zeek/bin```
### node.cfg
* Edit node.cfg in /opt/zeek/etc
* Uncomment the lines for logger, manager, proxy, worker1, and worker2.
* Set the host to zeek-david
* Set the interface for worker1 to ens160 
* Set the interface for worker2 to ens192
### node.cfg
* Edit networks.cfg in /opt/zeek/etc
* Comment out the lines for the Private IP spaces
* Add these lines
```
172.16.50.0/29    SEC350-DMZ
172.16.200.0/28    SEC350-MGMT
```
### zeekctl.cfg
* Edit zeekctl.cfg in /opt/zeek/etc
* Set LogRotationInterval to 86400
### local.zeek
* Edit local.zeek in /opt/zeek/share/zeek/site
* We want our logs in JSON format, so add this line at the end of the file. 
  - ```@load policy/tuning/json-logs
## Starting Zeek
* Run the command ```zeekctl```
* In the zeek CLI, run the command ```deploy```
## Linking Zeek and Splunk
* In the Splunk Web Interface go to Settings > Forwarding and Receiving 
* Add a receiver on 9997/tcp
* Use firewall-cmd to open 9997/tcp
* Download the Splunk Add-on for Zeek aka Bro to the computer you are accessing the web interface from
* Go into splunk and select Apps > Manage apps and then select Install app from file on the upper right
* Create an index for zeek
## Setting up Universal Forwarder on zeek-david
* Download the inputs.conf file and the splunkforwarder-8.0.5.deb file to your zeek system
* Install splunkforwarder-8.0.5.deb
  - ```splunkforwarder-8.0.5.deb```
* Move input.conf to /opt/splunkforwarder/etc/system/local
* Add the splunk forwarder to the path variable 
* Start splunk 
  - ```splunk start --accept-license```
* Enable boot start
  - ```splunk enable boot-start```
* Add a forward server 
  - ```splunk add forward-server 172.16.200.3:9997```

