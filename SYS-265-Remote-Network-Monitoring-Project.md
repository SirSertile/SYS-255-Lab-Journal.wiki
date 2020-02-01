# Installing Nagios Core
## Setting up NMON01
* NMON01 will be our Nagios Core server.
### Installing Nagios Core
* Run `wget https://raw.githubusercontent.com/SirSertile/SYS-255-Lab-Journal/master/nagios/nagioscoreinstall.sh` to download the autoinstaller
* Make sure to run `nagioscoreinstall.sh` as a sudoer. If you don't, it should detect this and exit. 
* The installer file only installs Nagios Core. 
### Installing Nagios Plugins
* Run `wget https://raw.githubusercontent.com/SirSertile/SYS-255-Lab-Journal/master/nagios/nagiosplugininstall.sh` to download the autoinstaller
* Make sure to run `nagiosplugininstall.sh` as a sudoer. If you don't, it should detect this and exit. 
* The installer file only installs Nagios Plugins. Make sure to run this after installing Nagios Core 
### Setting up Nagios Hosts
* Run `wget https://raw.githubusercontent.com/SirSertile/SYS-255-Lab-Journal/master/nagios/nagioshostcfgcreator.sh` to download the autoinstaller
* `nagioshostcfgcreator.sh` takes one of two flags when being run.
  - `-c` performs first time setup. Always run this first. This creates a directory for host files and alters the nagios config to take these files into account
  - `-h <IP>` uses a provided IP and DNS to create a host.cfg file. This requires DNS is working, otherwise something will definitely break. Provide it with a properly formatted IP of whatever host machine you're looking to monitor, and it should work right
  - `-w` run in conjunction with the `-h` flag will add config files which add compatibility with NCPA for Windows.
  - `-w` run in conjunction with the `-h` flag will add config files which add compatibility with NCPA for Linux.
* This will only monitor basic external services, not any internal states of the machine
# Setting up In-depth monitoring
## Windows 
### Configuring Firewall to allow Pings
* Left configured as default, Windows rejects pings. 
* Use the Windows Firewall with Advanced Security window and enable the File and Printer Sharing (Echo Request - ICMPv4-In)
* This allows the Windows host to respond to alive-checks from the Nagios Server.
### Installing NCPA 
* On your Windows endpoint, download NCPA from [nagios](https://www.nagios.org/ncpa/)
* On your Nagios server, run the `wget https://raw.githubusercontent.com/SirSertile/SYS-255-Lab-Journal/master/nagios/nagiosncpainstall.sh` to download the autoinstaller
* Run the bash script as sudo to install ncpa_listener.py 
## Linux/Unix
### Installing NRPE on the Nagios Server
* On your monitoring host run the command `wget https://raw.githubusercontent.com/SirSertile/SYS-255-Lab-Journal/master/nagios/nrpeinstall.sh` to download the autoinstaller
* Run the bash script as sudo to install the NRPE monitoring host
### Installing NRPE on the Linux endpoint
* On your Linux endpoint, run the `wget https://raw.githubusercontent.com/SirSertile/SYS-255-Lab-Journal/master/nagios/nrpehostinstall.sh` to download the autoinstaller
* Run the bash script as sudo to install the NRPE daemon
# Setting up Nagios Email Alerts 
* On your monitoring host run the command `wget https://raw.githubusercontent.com/SirSertile/SYS-255-Lab-Journal/master/nagios/Install.sh` to download the autoinstaller
* Run the bash script as sudo to install the functionality for email alerts.
## Setting up SSMTP
* Create a burner gmail account to send alerts using google's Gmail SMTP framework 
* Run these commands to make sure no other mailers are running 
  - `sudo systemctl stop sendmail`
  - `sudo systemctl stop postfix`
* Open the /etc/ssmtp/ssmtp.conf file. 
  - Required fields: 
  - root=burneraccount@gmail.com
  - mailhub=smtp.gmail.com:587
  - RewriteDomain=gmail.com
  - Hostname=localhost.localdomain
  - UseTLS=YES
  - UseSTARTTLS=Yes
  - TLS_CA_File=/etc/pki/tls/certs/ca-bundle.crt
  - AuthUser=burneraccount@gmail.com
  - AuthPass=burneraccountpassword
  - AuthMethod=LOGIN
###### NOTE: Substitute your burner account's credentials for burneraccount@gmail.com and burneraccountpassword
# Using Nagios
* To use Nagios, visit `http://(Server's IP)/nagios`
* The host information is under the Hosts tab
* The services tab gives more details about the services running on each computer from NCPA and NRPE on your hosts
