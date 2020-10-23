# Summary
## Setting up a domain on srv01
* On srv01, enter the Add Roles and Features Wizard
* Select the Active Directory Domain Services role
* Select the flag in the upper right hand corner. This should have a warning triangle.
* Select Promote this Server to a Domain Controller
* Select the Add a new forest option
* Set the name of the forest to be sec350.local
* Set a DSRM password
  - Your DSRM password is your last-ditch account password. Make sure it is written down. 
## Set up a Admin and Regular User
* Create an OU and name it AppLocker
* Create one named david-adm and one named david-reg
* Add david-adm to the Domain Admins group
* Add the david-reg user to the AppLocker OU
## Domain Joining BTV-01
* Set the default DNS to 172.16.150.5
* Search for Computer
* Select This PC
* Select Change name/Add Domain
* Select Change
* Click the domain button and hit OK
* Login with an admin account on the domain
* Restart the workstation
