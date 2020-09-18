# Summary
Sets up custom logging.
## Setting up a custom logging server
* Go onto log01.
* Edit the /etc/rsyslog.conf file.
* Recomment the lines under the provides UDP/TCP reception.
* Pull the files at either of these locations to the /etc/rsyslog.d folder
  - ```wget -c 10.0.17.3/sec350-FA20/03-sec350.conf```
  - ```wget -c https://raw.githubusercontent.com/SirSertile/SYS-255-Lab-Journal/master/SYS350/sec350.conf```
* Restart the rsyslog service.
* Go onto the web01 box and use the logger command to test your configuration.
* Check on the log01 box, and you should now have a custom directory tree for your logs from each specific machine. '
## Setting up authpriv logging on web01
* Add a line that says ```authpriv.* @172.16.50.5``` to the config file you created in ```/etc/rsyslog.d/```
* Add a line that says ```auth.* @172.16.50.5``` to the config file you created in ```/etc/rsyslog.d/```
* Use rw01 to **fail** to ssh in to web01 
## Setting up authpriv logging on fw01
* Enter this command
  - ```set system syslog host 172.16.50.5 facility authpriv level info```
* Commit and save
* Exit until you have to login 
* Login and **fail** a password at least once. 
* Install the tree package on log01 to inspect your logs
## Installing splunk
* wget the file at 10.0.17.3/sec350-FA20/splunk-8.0.5.rpm
* Use rpm to install the package
  - ```rpm -ivh splunk-8.0.5.rpm```
* Start splunk
  - ```cd /opt/splunk/bin```
  - ```./splunk start --accept-license```
  - Note which port splunk's web interface is running on. Usually 8000
* Set splunk to run on boot
  - ```./splunk enable boot-start```
* Allow splunk through the firewall
* Test the functionality by visiting the log01 machine's port 8000 with a web browser on rw01
## Setting up splunk
* Create an index called remote-syslog
* Settings > Data Inputs 
* Files & Directories > New Local File & Directory 
* Select the file or directory to monitor to be the /var/log/remote-syslog directory
* Select the source type to be Operating System > linux_messages_syslog
* Set the Segment Number to 4
* Set the index to remote-syslog

## Setting up SSH on fw01
* Change the default password
  - ```configure```
  - ```set system login user (user) authentication plaintext-password (password)```
* Commit and save
* Set vyos to listen to an address
  - ```set service ssh listen-address 10.0.17.150```
* Set vyos to have more verbose logging
  - ```set service ssh loglevel VERBOSE```
* Set vyos to send logs for authorization on a debug level
  - ```set system syslog host (log server IP) facility auth level debug```
* This logs accepted logins
* Commit and save

## Creating a named admin SSH user
* Enter configure mode
* Run this command 
  - ```set system login user (user) authentication plaintext-password (password)```
* You do not need give your new account admin privileges, as they are automatically sudo
* Go to the box you want to SSH from
* Generate an SSH key 
  - ```ssh-keygen -t rsa -f $HOME/.ssh/id_rsa```
* Transfer the ssh key to your vyos machine 
  - ```ssh-copy-id -i $HOME/.ssh/id_rsa.pub (username)@(IP of vyos)```