# Summary
* Used git to upload files to a remote repo 
* Created a script to automatically enable passwordless SSHing.
## Using Git
### Git Clone
* Creates a copy of a remote repo on the local machine
* `git clone <remote url>`
### Git Pull 
* Syncs the local repo with a remote repo
* Remote -> Local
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
### Git Push
* The files are stored on the local repo until you run git push
* Git push syncs the remote repo with the local repo
* Local -> Remote
* `git push`
## Secured SSH
* Install and run the [script](https://raw.githubusercontent.com/SirSertile/SYS-255-Lab-Journal/master/linux/centos7/secure-ssh.sh)
* $1 refers to the first argument passed. 
  - This is simple argument handling. If you want more complex handling, check out `getopts`
* `wget -O` allows you to rename a file when downloaded.
### Passwordless login
* To allow passwordless SSH login, you have to generate a private key on the system you are trying to login **from**.
  - `ssh-keygen -t rsa -C "<some name>"`
* Find a way to transfer the public key, which ends with a .pub extension to the system you are trying to login **to**. Solutions include:
  - Github
  - `scp` 
* Append the key to the /etc/ssh/sshd_config for the user you want to log into.