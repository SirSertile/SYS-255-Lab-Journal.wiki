# Summary 
## Setting up a second disk
### Creating a partition
* Identify the new sector with ```lsblk```
* Use the fdisk utility to open the new partition
  - ```fdisk (partition name)```
* When in the fdisk command line, use the command ```new``` or ```n```
* Use all the default options
* Run the ```write``` or ```w``` command
* Exit the utility
### Formatting the partition
* **Run** ```lsblk``` **again to make absolutely sure you know the right partition name, otherwise you may brick your system**
* Run the command ```mkfs.ext4 (partition name)```
### Mounting the new partition
* **Run** ```lsblk``` **again to make absolutely sure you know the right partition name, otherwise you may brick your system**
* Open /etc/fstab in the text editor of your choice, as root. 
* Create a new line that should read like this
```
(partition name)         (filesystem location to mount to)       ext4    defaults     0 0
```
* Save and exit the file
* Create the filesystem location using the ```mkdir``` command
* Tell the computer to re-read the fstab file with this command
  - ```mount -a```
### Creating a directory for Splunk
* ```cd``` to the new directory you created
* Create a directory for splunk
* Change the owner to the splunk user 
  - ```chown splunk (new splunk directory)```
* Stop the splunk service
  - ```systemctl stop splunk```
* Run this command
  - ```cp -rp /opt/splunk/var/lib/* (new splunk directory)```
* ```cd``` to /opt/splunk/etc
* Open splunk-launch.conf with your favorite text editor
* Change the line that says SPLUNK_DB to point to your new location of your splunk database directory
* Run the command ```unset splunk```
* Start the splunk service
 


