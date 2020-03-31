# Summary
## Setting up OUs via Powershell
* Install the AD module
  - `Import-Module ActiveDirectory`
* Create a new AD module
  - `New-ADOrganizationalUnit "SoftwareDeploy"`
* Move the User 
  - `Move-ADObject -Identity (LDAP path of object to be moved) -TargetPath (LDAP path of end location)`
  - To find the LDAP path, you have to work backwards from the root directory 
     * DC = domain name component
     * OU = organizational Unit
     * CN = Object Name
     * "CN=objectname,OU=someOU,DC=domainname,DC=local"
 - You can use `Get-ADUser` to get the user's LDAP name
 - You can use `Get-ADComputer` to get the computer's LDAP name
* Delete an OU
  - Remove Protect from accidental deletion 
    * `Set-ADOrganizationalUnit -ProtectedFromAccidentalDeletion $False`
  - Remove the actual OU
    * `Remove-ADOrganisationalUnit -Identity (LDAP name)`
## Setting up auto-install of Putty with Group Policy
* Set up a share on mgmt01 and add the putty .msi install file
* Install the Group Policy Management feature on the mgmt01 machine.