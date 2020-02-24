# Summary
## Configuring machines
* Ensure they all have a user named deployer who is a sudoer
* Enable passwordless elevation to sudo
  - `sudo echo -e "deployer \t ALL=(ALL) \t NOPASSWD:ALL" | sudo tee /etc/sudoers.d/deployer`
## Configuring controller
* Add the repository for ansible using the command `sudo apt-add-repository ppa:ansible/ansible -y`
* Update the package lists using `sudo apt-get update -y`
* Install sshpass, ansible, python-pip, and python-setuptools using  `sudo apt-get install sshpass ansible python-pip python-setuptools -y`
* Use pip to install the wheel, pywinrm, and pywinrm[kerberos] python packages using the command `sudo pip install wheel pywinrm pywinrm[kerberos]`
### Set up SSH to the target machines
* Create a SSH key with `ssh-keygen -t rsa`
* Use ssh-copy-id to copy it to the target machines
  - `ssh-copy-id /home/<username>/.ssh/id_rsa.pub deployer@<target machine>`