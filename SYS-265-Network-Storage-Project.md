# Summary
## Setting up machines initially
* Remember to add each machine to DNS
### Setting up Firewall 
* Set one interface to the LAN network
* Set one interface to the WAN network
* Set the LAN address to 10.0.5.2/24
* Set the WAN address to 10.0.17.2/24
* Ping 8.8.8.8 to test connection
### Setting up AD-DS
* Set the IP address to 10.0.5.5/24
* Set the default gateway to 10.0.5.2
* Add the AD Domain Services role 
* Add the DNS server role
* Add the DHCP server role
* Change the hostname and restart the computer
* Install Putty
#### Setting up User Accounts
* Create a Domain Admin account
* Make sure to add the Domain Admin account to the Domain Admins group
* Create a Domain User account
#### Setting up DNS forwarding
* If DNS is not forwarding, you need to set it up manually
* Right click on the DNS server in DNS manager and select properties
* Select forwarders
* Add the address of your default gateway
* Move that address to the top of the stack
#### Setting up DHCP
* Set up a DHCP zone 
* 10.0.5.100 - 254
* Set up the correct DHCP options 
### Setting up Workstation
* Make sure to change the name and join the domain 
## Setting up Network Managed Storage
### Network Architecture Overview
![Architecture Image](https://github.com/SirSertile/SYS-255-Lab-Journal/blob/master/moose/documentation/DavidSerateNetworkStorage.jpg?raw=true)
* You need 3 centos boxes with the according hostnames and IPs
  - mfsmaster : 10.0.5.10
    * Note: It is very important to moosefs that the master is named mfsmaster in DNS.
  - mfslog : 10.0.5.11
  - mfschunk : 10.0.5.12
    * Make sure this one has an additional hard disk for storage. 
* Network them with the correct default gateway, DNS, etc. 
  - Create corresponding DNS entries on the AD-DS server
  - Make sure they are on the LAN network!
* Add a user with sudo privileges to each of them
#### Domain Joining
* Run [this script](https://github.com/SirSertile/SYS-255-Lab-Journal/blob/master/moose/autojoin.sh?raw=true) to autojoin to the domain
  - What does this script do?
    * This installs these packages: realmd samba samba-common oddjob oddjob-mkhomedir sssd
    * It attempts a domain join to the domain specified by -d with the user specified with -u 
    * It then adds the Domain Admins group to the list of sudoers in Centos
  - For quick access, you can wget tiny.cc/zvillz
  - Make sure to specify a domain admin user with the -u flag
  - Make sure to specify a domain with the -d flag
* Now, you can SSH in from your server and not touch your boxes at all
* Make sure to wget [this script](https://raw.githubusercontent.com/SirSertile/SYS-255-Lab-Journal/master/moose/moosefsinstall.sh) for the next step and name it moosefsinstall.sh.
  - You can also `wget -O moosefsinstall.sh tiny.cc/12mllz`
  - This script adds the key stored [here](https://ppa.moosefs.com/RPM-GPG-KEY-MooseFS)
  - This script adds the [moosefs repo](http://ppa.moosefs.com/MooseFS-3-el7.repo)
### Setting up mfsmaster
#### Initial install
* Using the moosefsinstall previously downloaded, run it with the -m flag
* This specifies it as the master server.
* This installs the following packages:
  - `moosefs-master moosefs-cgi moosefs-cgiserv moosefs-cli`
* This also copies the mfsmaster.cfg.sample and mfsexports.cfg.sample and renames them as .cfg files in the /etc/mfs directory
* Use systemctl to enable and restart the `moosefs-master` service
* Run the command `mfscgiserv` to start the service.
#### Set up the firewall
* Add the http service to the firewall
* Add the following tcp ports to the firewall
  - 9425
  - 9419
  - 9420
  - 9421
* Refresh the firewall
#### Checking the functionality of mfscgiserv
* Visit 10.0.5.10:9425 to check the web interface
* Under the servers tab, you can check to see if your other servers are recognized.
* If it doesn't work, check your firewall, and run the `mfscgiserv` command again
#### Editing config files
##### Editing mfsexports.cfg
* Add a line that says `(IP address of your network)/(CIDR subnet mask) / rw,alldirs,admin,maproot=0:0`
* This is a very basic config that allows everyone on your network to mount this drive and have read/write controls
### Setting up mfslog 
* Using the moosefsinstall previously downloaded, run it with the -m flag.
* This specifies it as the metalog server.
* This installs the following packages:
  - `moosefs-metalogger`
* This also copies the mfsmetalogger.cfg.sample and renames it as a .cfg file in the /etc/mfs directory
* Use systemctl to enable and restart the `moosefs-metalogger` service
### Setting up mfschunk
* Using the moosefsinstall previously downloaded, run it with the -m flag
* This specifies it as the chunk server.
* This installs the following packages:
  - `moosefs-chunkserver`
* Open up port 9422/tcp
#### Setting up the second drive
* Use `lsblk` to determine which drive is used for data storage. 
* For this example, we are going to use /dev/sdb/ as our drive
* Run the command `parted --align optimal /dev/sdb/`
* In the parted prompt, run these commands
```
mklabel gpt
mkpart mfschunks1 0% 100%
```
* Install the xfsprogs package
* Format the new drive with xfs
  - `mkfs.xfs /dev/sdb1`
* Open /etc/fstab and add this line
  - `/dev/sdb1   /mnt/mfschunks1   xfs   defaults   0   0`
* Add the /mnt/mfschunks1 drive and mount it 
* Run these commands to allow Moosefs to own and access the drive
  - `chown mfs:mfs /mnt/mfschunks1`
  - `chmod 770 /mnt/mfschunks1`
* Add this line to /etc/mfs/mfshdd.cfg
  - `/mnt/mfschunks1`
* Enable the moosefs-chunkserver 
* To start it, run the command `mfschunkserver start`
### Using
#### Centos 7
* Install these packages 
  - `fuse fuse-devel moosefs-client`
* Create a mount point in /var/www/html
  - `cd /var/www/html`
  - `mkdir -p ./mfsmount`
  - `mfsmount ./mfsmount -H mfsmaster`
* Create a basic HTML file in a new folder at /mnt/mfs/html
* Set up a basic web server
   - Install httpd
   - Enable httpd as a service
   - Open port 80 in the firewall
   - Restart the httpd service
   - Create a basic page at index.html and refer to resources stored in ./mfsmount 

