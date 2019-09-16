##### User, Group, Other
* User - Who owns the file, usually who created the file.
* Group - The group the file is associated with 
* Other - Users who don't fall into the User or Group category
##### Octal
* Read - 4
* Write - 2
* Execute - 1

Add them together for the permissions for a certain category. 
###### i.e rwx = 7, rx = 5, rw = 6, wx = 3 no permissions = 0

To get a full 3 digit representation of the rwx permissions, concatenate 3 of these categories together. The order is user, group, then other.
##### Associated commands
###### `chmod (Octal or (groupname)(+ or -)(rwx)) filename`
* Changes file permissions of a file or folder
###### `addgroup groupname`
* Creates a group
###### `usermod -aG groupname username`
* Adds a user to a group
###### `chgrp groupname filename`
* Changes the group ownership of a file
###### `ls -ld path`
* Prints the path and rwx permissions
###### `ls -l path`
* Prints the files contained in the path and their rwx permissions

  
