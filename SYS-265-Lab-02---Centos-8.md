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
  - `nmcli con down eth1`
  - `nmcli con up eth1`