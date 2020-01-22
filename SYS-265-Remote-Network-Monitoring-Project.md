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