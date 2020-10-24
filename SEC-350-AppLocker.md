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
## Create a GPO for AppLocker
* Open up the Group Policy Management tool
* Right click on the AppLocker OU and select Create a GPO in this Domain, and link it here
* Name it AppLocker and set the Source Starter GPO to none
## Setting up default AppLocker Rules
* Edit the AppLocker GPO in Group Policy Management
* Select Computer Configuration > Policies > Windows Settings > Security Settings > Application Control Policies > Applocker
* Right Click on the Executable Rules option and select Create Default Rules
## Create AppLocker rule to Block by Publisher
* Right click and select Create Executable Rules
* Select Deny
* Select user as Everyone
* Select Publisher 
* Select putty.exe as a reference file
  - This denies all executables by the similar publisher
* Add an Exception
  - Select iexplore.exe as your exception file
  - This allows all microsoft programs
* Name it Block EXEs and select Create
## Create AppLocker Rule to block by path
* Right click and select Create Executable Rules
* Select Deny
* Select user as Everyone
* Select Path
* Delete the user name and replace it with a wildcard (*)
## Create AppLocker Rule to block by hash
* Right click and select Create Executable Rules
* Select Deny
* Select user as Everyone
* Select Hash
* Download your application of choice and select it using select file or select folder
## Configuring Enforcement of AppLocker Rules
* Select the AppLocker folder in the GPO Editor
* Select Configure rule enforcement
* Check the box labeled Configured for Executable Rules, and set the dropdown menu to Enforce Rules
* Go back to the Group Policy Management window, right click on AppLocker, and select Enforced
* Run ```gpupdate /force``` on btv01 to make sure group policies are updated.
## Enable Application Identity Service
* Run the Services app and right click on the Application Identity
* Do this to both your Domain Controller and the btv01 box