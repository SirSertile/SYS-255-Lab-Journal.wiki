#### Summary
#### Setting up an Organizational Unit for Group Policy
##### Creating an OU
* Log into the AD01 machine 
* Select Tools
* Select Active Directory Users and Computers
* Right click on your domain in the left hand bar
* Select New 
* Select Organizational Unit
##### Create a structure 
* With Nesting 
* SYS255
  * Accounts
  * Computers
  * Groups
##### Create users
* Create 3 users under Accounts
  * Alice
  * Bob
  * Charlie
* Check User must change password at next logon
##### Move WKS01
* Find your WKS01 computer under the main Computers group into your created Computers OU
##### Create a Group to control desktop wallpaper
* Create a group under SYS255/Groups
* Name it custom-desktop
* Select Global for Group Scope
* Select Security for Group Type
* Add Alice and Bob ( not charlie ) to the group 
##### Add Alice and Bob to custom-desktop
* Find the user in the SYS255/Accounts
* Right Click on the user
* Select Add to a group
* Enter custom-desktop as the object type
##### Setting Group Policy
* Select Tools
* Select Group Policy Management
* Expand the groups (Forest, Domains, david.local) until you find the SYS255 folder 
##### Creating Group Policy
* Right Click on the SYS255 Group
* Select Create a GPO in this domain, and Link it here
* Name it sys255-desktop
* Select the GPO
* Go to the Security Filtering box and select Add 
* Enter the custom-desktop name
* Select the Authenticated Users group
* Select Remove
* Go to the Security Filtering box and select Add 
* Enter the Domain Computers name
##### Delegation 
* Select the Delegation tab
* Select the Domain Computers group
* Select Advanced 
* Go into the Permissions for Domain Computers
* Select Deny for Apply group policy 
##### Defining the Group Policy 
* Download an image and save it to a new directory at C:/Wallpapers
* Right click on the wallpaper folder 
* Select Properties
* Select the Sharing tab
* Select Share
* Select Everyone 
##### Adding wallpaper
* In the Group Policy Management Editor, right click on sys255-desktop ( GPO you created ) 
* Select User Configuration > Policies > Administrative Templates > Desktop > Desktop > Desktop Wallpaper
* Select Enabled 
* Enter the wallpaper's path 
###### Note: remember to use nslookup to get the hostname and the AD01 server. Do not include the domain extension ( david.local ) 
###### Should look like \\servername\rest_of\the_path
##### Disable showing Last Login
* Create another GPO under SYS255/Computers called DisableLastLogin
* Apply the filter to Domain Computers, not Authenticated Users
* Remove it from Authenticated Users
* Select Computer Configuration > Policies > Security Settings > Local Policies > Security Options > Interactive logon: Don't display last signed-in
* Check Define this policy setting 
* Check Enabled 