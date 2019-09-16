* The config file for SSH is located at `/etc/ssh/sshd_config`
* nano into it as root
* Find the line called `PermitRootLogin yes`
* Uncomment it and change yes to no
* Add the line `AllowUsers (username)` to allow you to login with a specified username
* Run the command `systemctl restart sshd`