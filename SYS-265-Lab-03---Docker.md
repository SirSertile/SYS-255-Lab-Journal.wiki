# Summary
## Ubuntu tips and tricks
* On first install of Ubuntu, make sure to run ``sudo apt-get update``
* Install ranger ( file manager )
* When creating a new user on Ubuntu, the sudo group is sudo.
### Networking using netplan
* The config files for the network are located in /etc/netplan. 
* Edit the file to contain these lines.

``` dhcp4: no
addresses: [comma separated IP addresses, with CIDR in slash notation]
gateway4: GATEWAY_IP
nameservers:
    addresses: [comma separated IP addresses]
    search: [search domains separated by commas]
```

* Once the file has been saved, run ``sudo netplan apply``
* You may have to run ``sudo netplan generate`` before this if its not working
### Setting hostname
* Run the command ``sudo hostname CHOSEN_NAME``
* Edit the file at /etc/hostname to reflect this change. 
* Edit the file at /etc/hosts to associate 127.0.0.1 with your chosen name. 
### Firewall on Ubuntu
* Ubuntu uses Uncomplicated Firewall (ufw)
* `ufw status` shows the status, which can be enabled with `ufw enable` 
* `ufw allow ssh` allows ssh
* You need to allow the port shown in `docker ps` to allow the service to be accessed outside of the machine
## Docker
### Installing Docker
* Run the [Docker install script](https://github.com/SirSertile/SYS-255-Lab-Journal/blob/master/docker/dockerinstall.sh)
* Verify the install by checking if the docker service is running 
### Using Docker
* `docker run` starts docker
 - The -d is short for --detach, which specifies that the container created by docker should be run in the background. It will print the container’s ID. 
 - The -P flag is short for --publish-all. This publishes the exposed ports on the container to random ports on the host. This lets a container be accessed by external services 
## Installing Wordpress
* Run the script [wordpress install script](https://github.com/SirSertile/SYS-255-Lab-Journal/blob/master/docker/dockerwordpressinstall.sh).
* Open your browser and access localhost:8000 to configure wordpress.