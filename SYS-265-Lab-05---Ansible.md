# Summary
## Configuring machines
* Ensure they all have a user named deployer who is a sudoer
* Enable passwordless elevation to sudo
  - `sudo echo -e "deployer \t ALL=(ALL) \t NOPASSWD:ALL" | sudo tee /etc/sudoers.d/deployer`
## Configuring controller
* Add the repository for ansible
  - `sudo apt-add-repository ppa:ansible/ansible -y`
* Update the package lists
  - `sudo apt-get update -y`
* Install sshpass, ansible, python-pip, and python-setuptools.
  - `sudo apt-get install sshpass ansible python-pip python-setuptools -y`
* Use pip to install the wheel, pywinrm, and pywinrm[kerberos] python packages
  - `sudo pip install wheel pywinrm pywinrm[kerberos]`
### Set up SSH to the target machines
* Log into the deployer user on your controller
* Create a SSH key 
  - `ssh-keygen -t rsa`
* Use ssh-copy-id to copy it to the target machines
  - `ssh-copy-id /home/<username>/.ssh/id_rsa.pub deployer@<target machine>`
### Set up ansible 
* Create this directory structure: 
   ```
    ansible
    | roles
      | inventory.txt
* Useful commands
 - `mkdir -p ansible/roles`
* Enter the hostnames of your machines into inventory.txt
### Installing Apache with Ansible
* Categorize a machine as apache.
* Pull down the apache role from ansible-galaxy 
  - `ansible-galaxy install mariuszczyz.centos_apache -p roles/`
* Create a new playbook called apache.yml
 - Contents:
``` 
---
  - name: apache sys265
    hosts: apache
    become: true
    vars:
       install_utilities: true
       firewalld_enable: true
    roles:
    - mariuszczyz.centos_apache
