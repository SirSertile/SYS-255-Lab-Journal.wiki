# Summary
# Setting up the Shares
## Setting up network architecture on File System Nodes
* Network and domain join all your File System Nodes
* Run /Windows/System32/en-US/owershell.exe
  - You may need to cd to /Windows/System32/en-US/ and then run powershell.exe
## Setting up management server
* Install all the File Services Tools on your management Server. This is located under the Features tab in the Add Roles and Features Wizard.
* Go into Manage > Add Servers and add all the file system nodes
## Setting up shares on each file server
* Open up computer management
* Go to Shared Folders > Shares
* Right click to create a New Share 
* Create it with the desired settings.
* Set the sharing permissions to give admins full access, but everyone read only access
* Create a folder named after each machine (i.e dfs1 on dfs1-david)
# Setting up the Distributed File System
## Setting up the roles and features on the management server
* Add the DFS Management Tools Feature
* Add the DFS Replication and DFS Namespace Server Roles
## Setting up the roles on the file system nodes
* Add the DFS Replication Server role
## Create a DFS namespace on the Management Server
* Right click on the management server and select DFS Management
* Select Add Namespace
* Select your management server by name
* Name the new namespace dfsshare
  - On this step, choose the edit settings option
  - Select All users have Read and Write Permissions
* Wait for your namespace to be created. 
* Create a folder in the namespace by right clicking on your share and selecting new folder
* Name the folder SYS265
* Add targets pointing to the folders you created on your file system nodes
* Select yes when prompted if you want to create a replication group to synchronize the folders
* Make sure all of your file system nodes are listed in the Replication Eligibility tab
* Select the Full Mesh topology 
* It takes a while for the rules to propagate. Go get yourself a drink of water or something while you wait. 