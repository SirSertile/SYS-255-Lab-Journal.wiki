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
```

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
```

* [Playbook](https://raw.githubusercontent.com/SirSertile/SYS-255-Lab-Journal/master/ansible/apache.yml)
* Run your playbook
  - `ansible-playbook -i inventory.txt roles/apache.yml`
* You still have to allow port 80 through the firewall and create a basic html page at /var/www/html
## Setting up for Ansible on a Windows Host
* Run this command to download a script to install ansible
  - `wget https://raw.githubusercontent.com/ansible/ansible/devel/examples/scripts/ConfigureRemotingForAnsible.ps1 -outfile ansible.ps1`
* Run this command to allow the file to be run
  - `Unblock-File .\ansible.ps1
* Run the file with the verbose flag
  - `.\ansible.ps1 -Verbose`
* Set up your inventory file 
```
[windows]
<windows hostname>
[windows:vars]
ansible_user:<user that is Admin on target machine>
ansible_connection=winrm
ansible_winrm_server_cert_validation=ignore
ansible_winrm_transport=ntlm
ansible_winrm_port=5986
```
* Run this command to make sure you can ping your windows host
  - `ansible windows -i inventory.txt -m win_ping --ask-pass -vvv`
* Download the playbook [here](https://raw.githubusercontent.com/SirSertile/SYS-255-Lab-Journal/master/ansible/windows_software.yml)