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
* **Run** ```lsblk``` **again to make absolutely sure you know the right partition name**
* Run the command ```mkfs.ext4 (partition name)```