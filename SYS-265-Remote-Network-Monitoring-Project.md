# Installing Nagios Core
## Setting up NMON01
* NMON01 will be our Nagios Core server.
### Installing Nagios Core
* Run `wget https://raw.githubusercontent.com/SirSertile/SYS-255-Lab-Journal/master/nagioscoreinstall.sh` to download the autoinstaller
* Make sure to run `nagioscoreinstall.sh` as a sudoer. If you don't, it should detect this and exit. 
* The installer file only installs Nagios Core. 
### Installing Nagios Plugins
* Run `wget https://raw.githubusercontent.com/SirSertile/SYS-255-Lab-Journal/master/nagiosplugininstall.sh` to download the autoinstaller
* Make sure to run `nagiosplugininstall.sh` as a sudoer. If you don't, it should detect this and exit. 
* The installer file only installs Nagios Plugins. Make sure to run this after installing Nagios Core 
### Setting up Nagios Hosts
* Run `wget https://raw.githubusercontent.com/SirSertile/SYS-255-Lab-Journal/master/nagioshostcfgcreator.sh` to download the autoinstaller
* `nagioshostcfgcreator.sh` takes one of two flags when being run.
  - `-c` performs first time setup. Always run this first. This creates a directory for host files and alters the nagios config to take these files into account
  - `-h <IP>` uses a provided IP and DNS to create a host.cfg file. This requires DNS is working, otherwise something will definitely break. Provide it with a properly formatted IP of whatever host machine you're looking to monitor, and it should work right
* This will only monitor basic external services, not any internal states of the machine
# Setting up In-depth monitoring
## Windows 
### Configuring Firewall to allow Pings
* Left configured as default, Windows rejects pings. 
* Use the Windows Firewall with Advanced Security window and enable the File and Printer Sharing (Echo Request - ICMPv4-In)
### Installing NCPA 
* On your Windows endpoint, download NCPA from [nagios](https://www.nagios.org/ncpa/)
* On your Nagios server, run the `wget https://raw.githubusercontent.com/SirSertile/SYS-255-Lab-Journal/master/nagiosncpainstall.sh` to download the autoinstaller
* Run the bash script as sudo to install ncpa_listener.py 
## Linux/Unix
### Installing NRPE on NMON01
* NRPE ( Nagios Remote Plugin Executor ) allows Nagios to monitor private services on a Linux/Unix machine. 
* Public services, like HTTP can be monitored by Nagios as they are open to the outside, but private resources and services, like disk % occupied need NRPE to be checked.
* interfaces with an NRPE 