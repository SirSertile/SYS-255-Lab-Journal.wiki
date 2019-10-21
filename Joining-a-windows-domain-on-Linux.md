* Run this command
* `yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd`
* Installs requisite components 
* `realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local
realm list`
* This enables you to join the domain using a domain admin credentials.