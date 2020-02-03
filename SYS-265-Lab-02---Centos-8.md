# Summary
## Setup
* Initial setup steps are the same - useradd, passwd, and usermod all work as expected 
* nmtui works normally - remember to sudo it to change the hostname. 
* For some reason, nmtui doesn't automatically change the network configs, you have to deactivate/reactivate the connection
* Additionally, using `systemctl restart network` does not work. This hints at a change in the network daemons.
## nmcli
* nmcli is a new method of interfacing with network-manager in Centos 8 
* running `nmcli` without any arguments returns a fairly helpful network overview.
* nmcli accepts -h, --h, -help, and --help to pull up help dialogs
* nmcli has two manpages, nmcli and nmcli-examples
### Changing the Static IP with nmcli
* `nmcli connection modify` shortens to `nmcli con mod` 
* Commands to set up a static IP
  - `nmcli con mod (interface) ipv4.method manual`
  - `nmcli con mod (interface) ipv4.address (IPv4 address with CIDR in slash notation)`
  - `nmcli con mod (interface) ipv4.gateway (gateway IP)`
  - `nmcli con mod (interface) ipv4.dns (DNS address)`
  - `nmcli con mod (interface) autoconnect yes`
* Lower and raise the interface to lock in changes 
  - `nmcli con down (interface)`
  - `nmcli con up (interface)`
  - `nmcli con down (interface) & nmcli con up (interface)` lowers and raises the interface without killing the SSH session. 
## cockpit
* On starting centos8, you should receive a message about activating the web console. 
* The command is `systemctl enable --now cockpit.socket`
* It should enable the service, start the service, and open ports in the firewall. Check that this has been done with these commands. 
  - `firewall-cmd --list-all`
  - `systemctl status cockpit`
* Cockpit runs on TCP port 9090, so you can visit this in a web browser and login with credentials. 
### Managing multiple machines with cockpit
* Cockpit does NOT come default with the ability to manage multiple machines.
* This requires the cockpit-dashboard package
* `yum install -y cockpit-dashboard`
* Make sure to install cockpit on the remote host you want to manage
  - `yum install -y cockpit` 
  - `systemctl enable cockpit`
  - `firewall-cmd --add-service=cockpit --permanent`
  - `firewall-cmd --reload`
* Go back to your main cockpit host. Restart the cockpit service.
* Reload your cockpit page in the web browser. 
* The dashboard is on the sidebar. Click on it, and find the plus icon to add a new host. 
* If your account is not domain-wide, it will ask to have account credentials. Enter these, and you should be able to manage your remote host.
## Joining domain
* `sudo realm -v join (domain name)`
* Make sure  to run this as sudo - this is required! 
### Setting up AD group as sudoers
* Using a the command `sudo visudo`, edit the sudoers file
* The syntax for adding a domain group is `%(domain name)//(domain group name) ALL=(ALL) ALL`
* For spaces in a domain group name, like in Domain Admins, you need to escape the space with a slash. 
  - i.e `Domain\ Admins`