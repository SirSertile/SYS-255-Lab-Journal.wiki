# Summary
* Used git to upload files to a remote repo 
## Using Git
### Git Clone
* Creates a copy of a remote repo on the local machine
* `git clone <remote url>`
### Git Pull 
* Pulls down from a remote repo
* `git pull`
### Git Add
* Adds files to the commit. Select them by name.
* `git add <filename>`
* `git add -A`
  - This adds all the files to the commit.
### Git Commit
* Attaches a useful (or not useful) message to your commit
* `git commit -m "<message text>"`
### Git Checkout
* Reverts all changes since the last pull
* `git checkout .`
## Secured SSH
* Install and run the [script](https://raw.githubusercontent.com/SirSertile/SYS-255-Lab-Journal/master/linux/centos7/secure-ssh.sh)
* $1 refers to the first argument passed. 
  - This is simple argument handling. If you want more complex handling, check out `getopts`
* `wget -O` allows you to rename a file when downloaded.